# Handoff — Simular días y cortes (sandbox)

**Fecha:** 2026-09-06  
**Estado:** **pendiente de implementar**. Este archivo es el plan cerrado para retomarlo.  
**Escenario elegido:** opción C — varios días en el calendario **y** varios cortes el mismo día.  
**Entrada general:** [`AI-ONBOARDING-basic.md`](./AI-ONBOARDING-basic.md)  
**Finanzas / cierre / reset:** [`AI-HANDOFF-FINANZAS-2026-08.md`](./AI-HANDOFF-FINANZAS-2026-08.md)

---

## 1. Qué se quiere poder hacer

Simular actividad y Cierre de turno **sin cambiar la fecha del Mac**:

1. Fijar fecha sistema = día 01 10:00 → ventas → Cierre de turno
2. Fijar día 01 18:00 → más ventas → **segundo cierre el mismo día**
3. Fijar día 02 11:00 → ventas → cierre
4. Fijar día 03 → igual

El dashboard Ingresos (`GET /corte-venta/search`) debe mostrar 01, 02, 03 como días distintos.

Hoy **no se puede**: `DateUtils.obtenerFechaSistema()` es `LocalDateTime.now()` de la JVM. Todo cae en el instante real de la máquina.

---

## 2. Por qué el corte necesita fecha + APIs reales

El modal **Cierre de turno** (`GET /corte-venta/consultar-rango` + `POST /corte-venta`) **no filtra por sesión**. Agrega:

- **Ventas:** `historial_recibo` + `historial_recibo_pago` (después del último corte / watermark)
- **Egresos** (opcional): `egreso` con `metodo_pago_id` en el rango
- **Movimientos OF** (opcional): traslados, no ventas
- **Base efectivo:** `POST /corte-venta/base-inicial` (tras reset) o `base_siguiente_efectivo` del corte anterior

Sin override de fecha, “Hasta actualmente” = ahora real. Sin pasar por APIs de cobro, el corte puede cuadrar y el ledger/inventario no.

```
setFecha → ventas/egresos (APIs POS) → Cierre de turno UI
                ↑
     otro horario mismo día o día siguiente
```

---

## 3. Repos, sandbox y archivos ancla

| Rol | Path / dato |
|-----|-------------|
| BE | `pos-relational-data-service` |
| FE | `infinito-ai-front` |
| Reloj hoy | `src/main/java/.../util/DateUtils.java` — `LocalDateTime.now().truncatedTo(SECONDS)` |
| Sandbox admin | `controllers/SandboxAdminController.java` — `/sandbox/*`, `@PreAuthorize admin` |
| Reset | `POST /sandbox/reset-datos-transaccionales` — flag `sistema.sandbox.habilitarEndpointResetTransacciones` |
| Consulta BD | `POST /sandbox/consulta-bd` — flag `sistema.sandbox.habilitarEndpointConsultaBd` |
| Perfil sandbox | `application-sandbox.properties` — puerto **8188**, BD `controlneg_rmx_db_sandbox` |
| Dev | puerto **8088**, BD `controlneg_rmx_db` |
| FE cierre | `infinito-ai-front/src/app/pages/apps/financiero/ingresos/cierre-ventas/` |

Los beans sandbox **no** usan `@Profile("sandbox")`. El candado es el JSON en `configuracion_app.key=sistema` + rol admin. Aun así, implementar solo contra **8188 / sandbox**.

---

## 4. Cómo mover la fecha (decisión)

### A. Fecha del backend (implementar esto)

La JVM ignora el calendario del Mac. Solo el POS “vive” en el día simulado.

- Inyectar `Clock` o `AtomicReference<LocalDateTime>` en `DateUtils`
- Sin override → `LocalDateTime.now()` (prod igual que hoy)
- Override **solo** si el gate sandbox está on (`configuracion_app.sistema.sandbox.habilitarFechaSistema`)
- API admin, mismo estilo que `SandboxAdminController`:
  - `GET /sandbox/fecha-sistema` → fecha efectiva
  - `PUT /sandbox/fecha-sistema` body `{ "fecha": "2026-09-01T10:00:00" }`
  - `DELETE /sandbox/fecha-sistema` → volver al reloj real
- Persistencia: **en memoria del proceso** (se pierde al reiniciar el JAR). No guardar en BD.
- Cubrir también `LocalDateTime.now()` / `LocalDate.now()` **fuera** de DateUtils en cobro, historial de pago, corte y egreso. Si no, el corte y la venta pueden quedar en días distintos.

Opcional: `-Dsandbox.fecha-sistema=2026-09-01T10:00:00` al arrancar el JAR (mismo override, sin request).

### B. Fecha del servidor (no hacer en el Mac)

- **No** `sudo date` en macOS (SIP, NTP lo revierte, afecta certs / iCloud).
- Si el “servidor” es `java -jar` local, A y B son lo mismo: fecha del **proceso Java**.
- Docker/VM con reloj propio: innecesario en el Air si A existe.

---

## 5. Cómo generar la actividad (después de fijar la fecha)

Mismo generador, dos gatillos:

- `POST /sandbox/simular-dia` (admin + flag `habilitarEndpointSimularDia`)
  - body ejemplo: `{ "ventasEfectivo": 6, "ventasDigital": 3, "egresos": 1 }`
- Script `pos-relational-data-service/scripts/sandbox/simular-dia.sh` (zsh + curl) contra `http://localhost:8188`

Debe pasar por **APIs reales de cobro/egreso** (no INSERT SQL) para que `historial_recibo_pago`, MOF y watermarks coincidan con el cierre.

**Cierre:** hacerlo en la UI (Cierre de turno). Flag `cerrarTurno` en el endpoint: opcional, no obligatorio en el primer corte.

**No** seed SQL de ventas: rompe ledger e inventario.

---

## 6. Flujo de prueba cuando esté implementado

Tras reset sandbox + base inicial:

1. `PUT /sandbox/fecha-sistema` → `2026-09-01T10:00:00` → simular ventas → Cierre en UI
2. `PUT` → `2026-09-01T18:00:00` → simular ventas → segundo Cierre (el rango “desde último cierre” arranca al fin del corte de las 10:00)
3. `PUT` → `2026-09-02T11:00:00` → simular → Cierre
4. Ingresos (`GET /corte-venta/search`) muestra 01 y 02 como días distintos
5. `DELETE /sandbox/fecha-sistema` → reloj real

El frontend no necesita “fecha sistema”: “Hasta actualmente” = fecha del BE.

---

## 7. Checklist de implementación (cuando se retome)

1. Reloj sandbox en `DateUtils` + gate `habilitarFechaSistema`
2. `GET` / `PUT` / `DELETE /sandbox/fecha-sistema` en `SandboxAdminController`
3. Auditar `LocalDateTime.now()` / `LocalDate.now()` en cobro, corte, egreso, historial pago
4. Generador `POST /sandbox/simular-dia` (y/o script zsh) vía servicios de cobro
5. Flags en `configuracion_app.sistema.sandbox.*` — sin flag = 403 aunque alguien pegue a `:8088`
6. Probar secuencia 01 (2 cortes) → 02 → 03
7. No commitear hasta que lo pidan

---

## 8. Riesgos

- Sin gate, un PUT de fecha en prod (`:8088`) sería grave. 403 si el flag está apagado.
- Override en memoria: al reiniciar el JAR vuelve “hoy”. Eso es deseable.
- El corte usa watermarks globales, no sesión: dos cierres el mismo día son válidos si hay actividad entre medias.
- Catálogos no se tocan; el reset v3 ya borra transacciones.

---

## 9. Decisiones ya tomadas (no reabrir)

| Tema | Decisión |
|------|----------|
| Escenario | Varios días + 2+ cortes el mismo día |
| Reloj | Override en el BE, independiente del Mac |
| `sudo date` | Descartado |
| Seed SQL de ventas | Descartado |
| Dónde corre | Sandbox `:8188` / `controlneg_rmx_db_sandbox` |
| Quién cierra el turno | UI por defecto; `cerrarTurno` opcional después |
