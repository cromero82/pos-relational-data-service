# Handoff finanzas — Orígenes, ledger, cierres (2026-08)

**Fecha:** 2026-08-05 (rev. **2026-08-05 tarde**: egreso sin MP + reset operativo v2)  
**Fork de contexto:** finanzas «movimientos»  
**Supersede parcialmente:** `infinito-ai-front/.../ONBOARDING-FINANZAS-ORIGENES-CIERRES.md` (julio 2026) en todo lo marcado abajo como *ya implementado*.  
**Entrada general:** [`AI-ONBOARDING-basic.md`](./AI-ONBOARDING-basic.md)  
**Debug HAR / Monitor FE:** [`AI-HANDOFF-MONITOR-2026-08.md`](./AI-HANDOFF-MONITOR-2026-08.md)  
**Reset de prueba:** `prompts-general-pos/RESET-TABLAS-FINANCIERAS-TRANSACCIONALES.md` + `reset-tablas-financieras-transaccionales-v2.sql`

---

## 1. Repos y paths

| Rol | Path |
|-----|------|
| BE | `/Users/carlosromero/Documents/dev/repos/pos-relational-data-service` |
| FE | `/Users/carlosromero/Documents/dev/repos/infinito-ai-front` |
| SQL migraciones | `pos-relational-data-service/src/main/resources/doc/contextos/database/` |
| Reset operativo | `/Users/carlosromero/Documents/dev/repos/prompts-general-pos/` |
| Planes FE | `infinito-ai-front/.cursor/rules/movimientos-almacen/` |

BD: PostgreSQL `controlneg_rmx_db`. Sin Flyway ni runner: el SQL `NN_…` se aplica a mano (DBeaver/psql).

---

## 2. Delta vs handoff julio 2026 (lo que YA no está pendiente)

| Tema | Estado Ago 2026 |
|------|-----------------|
| Watermark historial recibo | `corte_venta.ultimo_historial_recibo_id` |
| Watermark movimientos OF | `corte_venta.ultimo_movimiento_origen_fondos_id` (`22_…`) |
| `consultar-rango` | Ventas afterId; egresos por rango; movimientos afterId (excluye egreso/venta del desglose “movimientos”) |
| Base por medio | Desde `base_siguiente_efectivo` / detalle corte anterior |
| Distribución efectivo | Traslados ledger + `base_siguiente_efectivo` (`23_…`) |
| Base inicial instalación | Motivo `INVERSION_INICIAL_BASE` + modal FE post-login admin (`24_…`) |
| Caja Menor ≠ MP “base proveedores” | Unlink `26_…` + egreso **sin** exigir MP |
| Columna referencia ledger | `id_referencia` (rename de `origen_id`) `27_…` |
| Rango Desde/Hasta en UI | min/max de **venta o movimiento** post-watermark |
| Egresos en UI cierre | Signo negativo (solo display) |
| Observación egreso en ledger | `Egreso #N: PROVEEDOR (desc)` |
| UI orígenes | Hijos colapsables, DnD hijo→padre/hermanos, footer tips, fila mov. seleccionada, doble clic JSON |
| Modal traslado | Saldo = **total parcial** (ledger + tickets sin corte); sin hint duplicado |
| UI cierre | Totales en tabla alineada (`colgroup` + `table-layout: fixed`), tipografía 12px, sin hueco MDC (`flex-grow: 0`) |
| Shortcut FE | Nav «Crear Egreso» → `egresos?nuevo=1` |
| Egreso Caja Menor / General | **Prima `origenFondosId`**; `metodoPagoId` nullable |
| Reset prueba | Script **v2** en `prompts-general-pos` (incl. `egreso`, `estadistica_fin`, `flujo_dinero`) |
| Monitor (transversal) | Botón layout + modales; Ver detalle HAR — ver handoff Monitor |

---

## 3. Migraciones post-B8 (orden)

Tras `20_corte_venta_workflow.sql`:

| SQL | Efecto |
|-----|--------|
| `21_fix_traslado_destino_check.sql` | Constraint destino en traslados |
| `22_corte_venta_ultimo_movimiento.sql` | Watermark MOF en corte |
| `23_distribucion_efectivo.sql` | `base_siguiente_efectivo` + soporte distribución |
| `24_base_inicial_caja.sql` | Motivo / seeds base inicial |
| `25_repair_entrada_venta_corte1.sql` | **Solo repair de prueba** — no va en migrate prod |
| `26_unlink_caja_menor_metodo_pago.sql` | Quita MP de Caja Menor |
| `27_movimiento_id_referencia.sql` | `origen_id` → `id_referencia` |

Los SQL `NN_…` de `database/` se aplican en orden (hasta `27`; salvo `25_repair`, de prueba).

---

## 4. Modelo ledger (campos vigentes)

Entidad `MovimientoOrigenFondos`:

- `origen_fondos_id`, `origen_destino_id` (traslado)
- `tipo_movimiento`, `valor` (>0), `impacto` (±)
- `saldo_antes`, `saldo_despues`
- `motivo_movimiento_id`, `observacion`, `tercero_nombre`
- `origen_tipo` + **`id_referencia`** (egreso, corte, …) — FE acepta legacy `origenId`
- `grupo_traslado_id`
- `metodo_pago_id` — **opcional** (null en O.F. sin medio)

Tipos: `ENTRADA_MANUAL`, `ENTRADA_PRESTAMO`, `ENTRADA_VENTA`, `TRASLADO`, `SALIDA_EGRESO`, `AJUSTE_SALDO`, `AJUSTE_CIERRE`, `REVERSO_*`, …  
`origen_tipo` frecuentes: `BASE_INICIAL`, `EGRESO`, `CORTE_VENTA`, `DISTRIBUCION`, …

Saldo origen: `SUM(impacto)`. Nunca update directo de saldo.

---

## 5. Regla de producto: egreso prima origen de fondos

**Bug corregido (HAR Ago 2026):** egreso desde Caja Menor →  
`400 No se pudo determinar el método de pago para la cuenta seleccionada.`

**Comportamiento vigente:**

| Pieza | Comportamiento |
|-------|----------------|
| `OrigenFondosServiceImpl.resolverMetodoPagoId` | Devuelve `Long` o **`null`** (no lanza si no hay MP en cuenta/ancestro) |
| `EgresoServiceImpl.validarOrigenFondos` | Obliga `origenFondosId` visible; setea `metodoPagoId` resuelto (nullable) |
| `EgresoServiceImpl.validarMetodoPago` | Solo valida si `metodoPagoId != null` |
| FE `egreso-edit` | Envía `metodoPagoId: origen.metodoPagoId ?? null` (nunca `0`) |
| Ledger `registrarSalidaEgreso` | Usa cuenta OF; no exige MP |

Cuentas típicas sin MP: **Caja Menor**, **Caja General** (`26_unlink…`).  
Los egresos sin MP **no** entran en el desglose por método de `consultar-rango` (agregación por `metodo_pago_id`); sí descuentan el saldo del O.F.

---

## 6. Endpoints BE (vigentes)

### Orígenes
```text
GET /origenes-fondos
GET /origenes-fondos/para-egreso
GET /origenes-fondos/arbol
GET /origenes-fondos/arbol-egreso
GET /origenes-fondos/{id}
```

### Movimientos
```text
GET  /movimientos-origen-fondos?origenFondosId=
POST /movimientos-origen-fondos/entrada-manual
POST /movimientos-origen-fondos/prestamo
POST /movimientos-origen-fondos/traslado
POST /movimientos-origen-fondos/ajuste
```

### Corte / distribución / base
```text
GET  /corte-venta/consultar-rango?fechaIni&fechaFin&ultimoCorte&actual
POST /corte-venta
GET  /corte-venta/distribucion-pendiente
POST /corte-venta/{id}/distribucion-efectivo
GET  /corte-venta/base-inicial-pendiente
POST /corte-venta/base-inicial          # admin
PUT  /corte-venta/{id}/finalizar-revision
DELETE /corte-venta/{id}                # soft-delete último, admin
```

### Motivos
```text
GET /motivos-movimiento
```

Categorías: `AJUSTE`, `BOLSILLO`, `DESFASE_CIERRE`, `BASE_TURNO`, …

---

## 7. Lógica crítica `consultar-rango` (no romper)

Archivo: `CorteVentaServiceImpl.consultarRango`.

Si `ultimoCorte=true`:

1. Último corte no eliminado → watermarks + bases.
2. **fechaIni** = `min(primera venta id>wm, primer movimiento id>wm)` o `fecha_fin` del corte.
3. Si `actual=true`: **fechaFin** = `max(última venta, último movimiento)` post-wm; si no hay, `now`.
4. Ventas: afterId historial.
5. Movimientos “otros”: afterId excluyendo `SALIDA_EGRESO`, `ENTRADA_VENTA`, `REVERSO_ENTRADA_VENTA`.
6. Egresos: por rango fechas (solo los que tengan `metodo_pago_id` cuentan en columnas por MP).
7. Neto fila ≈ `base + ventas - egresos + movimientos`.

---

## 8. Base inicial (modal «Entrada manual»)

`CorteVentaServiceImpl.obtenerBaseInicialPendiente()` → `pendiente=true` solo si:

1. No hay `corte_venta` con `estado <> 'eliminado'`, **y**
2. No hay `movimiento_origen_fondos.origen_tipo = 'BASE_INICIAL'`, **y**
3. Existen motivo `INVERSION_INICIAL_BASE` y origen `Caja: Efectivo`.

**FE:** solo se abre en **login admin** (`login.component.ts`), después de chequear distribución pendiente.  
Refrescar la página o navegar a Financiero **no** abre el modal.

Si el reset SQL quedó en transacción abierta (DBeaver Auto-commit OFF sin Commit), el BE sigue viendo `BASE_INICIAL` → parece “intermitente”. Ver §9.

---

## 9. Reset operativo de prueba (obligatorio conocer)

**No** truncar solo `movimiento_origen_fondos` + cortes: hay que vaciar también **`egreso`**, tickets/recibos, `estadistica_fin`, `flujo_dinero`, etc.

| Artefacto | Uso |
|-----------|-----|
| `prompts-general-pos/reset-tablas-financieras-transaccionales-v2.sql` | Canónico |
| `prompts-general-pos/RESET-TABLAS-FINANCIERAS-TRANSACCIONALES.md` | Instructivo IA/humano |
| `prompts-general-pos/apply-reset-tablas-financieras-transaccionales.sh` | Wrapper `psql` → v2 |

**DBeaver:**

1. Auto-commit **ON** (recomendado).
2. Ejecutar como **script** (`Alt+X`), no sentencia a sentencia.
3. Debe salir NOTICE `OK base inicial pendiente…` (asserción falla si queda BASE_INICIAL/corte).
4. El v2 **no** usa `BEGIN`/`COMMIT` externos (evita truncates no visibles al BE).
5. Luego: **logout + login admin**.

Conservar: `origen_fondos`, `metodo_pago`, `motivo_movimiento`, `proveedor`, productos, establecimiento.

---

## 10. Flujos de producto

### Instalación / primer turno
1. Reset v2 (opcional en ambiente limpio) → logout.
2. Login admin → modal **Entrada manual** (base caja).
3. Ventas / egresos (incl. Caja Menor) / movimientos OF.
4. Cierre de turno → distribución efectivo (admin) o logout cajero.

### Orígenes UI
- Total parcial raíz = ledger + tickets sin corte.
- Hijos: ledger en tarjeta.
- DnD: hijo solo padre/hermanos; warning footer si inválido.
- Traslado: parcial en opciones del select.
- Tabla movs: `selected-row` persistente (no `:focus`).
- «Ver» si `id_referencia` + EGRESO / CORTE_VENTA / CIERRE (no DISTRIBUCION).

### Cierre UI
- Egresos sistema con signo − (display).
- Totales alineados a columnas; compactar gaps MDC.

---

## 11. Archivos a tocar con cuidado

**BE**

- `services/impl/CorteVentaServiceImpl.java`
- `services/impl/MovimientoOrigenFondosServiceImpl.java`
- `services/impl/EgresoServiceImpl.java`
- `services/impl/OrigenFondosServiceImpl.java` (`resolverMetodoPagoId` nullable)
- `entities/MovimientoOrigenFondos.java`, `CorteVenta.java`, `Egreso.java`

**FE**

- `pages/apps/financiero/origenes-fondos/**`
- `pages/apps/financiero/egresos/egreso-edit/**` + `service/egresos.service.ts`
- `pages/apps/financiero/ingresos/cierre-ventas/**`
- `pages/apps/financiero/ingresos/distribucion-efectivo-dialog/**`
- `pages/apps/financiero/ingresos/base-inicial-dialog/**`
- `auth/login/login.component.ts` (base inicial / distribución post-login)
- `layouts/services/footer.service.ts`

---

## 12. Pendientes / issues de producto (sin GitHub issue)

1. **Multi-caja + turno al login** — diseño en `temporal/prompts.prompt`; no cerrado.
2. **Permisos por origen en modo estricto** — flag existe; matriz UI pendiente.
3. **CRUD orígenes / motivos / tipos** — solo lectura + seed SQL.
4. **Idempotencia edición egreso** — riesgo doble compensación (julio).
5. **DIAN / emisión XML** — `documento_venta` existe; falta emisor UBL/`PaymentMeans` (multipago BD+caja ya operativo: `MULTIPAGO-MEDIOS-POR-TICKET.md`).
6. **Anulación ticket ↔ ledger** — pendiente (incl. líneas `historial_recibo_pago`).
7. **Egresos sin MP en cierre** — hoy no aparecen en columnas por método; evaluar si deben verse en otra fila/resumen (producto).

### Hecho desde este handoff (ago 2026+)

- Multipago: `30_historial_recibo_pago`, `pagos[]` en pago, corte por líneas, tirilla/historial, `GET …/pagos`.
- Crear/archivar origen hijo; egreso sin MP; reset v2; etc. (secciones anteriores).

Al retomar: HARs (Monitor) + JSON doble clic orígenes + `consultar-rango` + conteos post-reset + smoke mixto.

---

## 13. Checklist antes de cambiar código

- [ ] BE / FE activos (código al día)
- [ ] Migraciones `21`–`28` + `30_` aplicadas
- [ ] Usar `id_referencia`, no `origen_id`
- [ ] Fechas cierre: ventas **y** movimientos
- [ ] Ventas por medio: agregar desde `historial_recibo_pago`, no solo `historial.total`
- [ ] No mezclar ledger vs total parcial en UI traslado
- [ ] Egreso: no exigir MP si el O.F. no tiene
- [ ] Reset prueba: script **v2**, no truncate parcial
- [ ] No commit/push sin petición explícita

---

## 14. Commits de referencia

| Repo | Commit | Nota |
|------|--------|------|
| BE | `b5d23e8` | `idReferencia` |
| BE | `e7b8563` | movimientos / egresos / orígenes |
| FE | `f51a8b2` | orígenes + Monitor Ver detalle |
| FE | `bc44b71` | orígenes, establecimiento, HARs |

Cambios posteriores en working tree (egreso nullable MP, polish UI, reset docs) pueden no estar commiteados: verificar `git status`.

Última actualización de este handoff: **2026-08-05 (tarde)**.
