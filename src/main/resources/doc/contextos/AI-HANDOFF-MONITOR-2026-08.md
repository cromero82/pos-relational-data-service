# Handoff — Monitor (bug-reporter HAR) FE

**Fecha:** 2026-08-05  
**Repo:** `infinito-ai-front`  
**Código:** `src/app/core/bug-reporter/`  
**Entrada general:** [`AI-ONBOARDING-basic.md`](./AI-ONBOARDING-basic.md)

Nombre **interno** del módulo: `bug-reporter`. Nombre **visible** al usuario: **Monitor**.

---

## 1. Para qué sirve

Captura peticiones HTTP del FE (interceptor) para depurar / enviar a Cursor AI:

- Copiar al portapapeles
- Limpiar buffer
- **Ver detalle** — tabla + editor JSON + borrado de secciones  
  (no hay descarga de archivo; se quitó «Exportar JSON»)

Ícono: `mat:monitor` (sin tooltip en el botón).

---

## 2. Arquitectura (importante)

| Pieza | Archivo | Rol |
|-------|---------|-----|
| Interceptor | `bug-reporter.interceptor.ts` | Captura HTTP (omite assets estáticos) |
| Service | `bug-reporter.service.ts` | Buffer en memoria (max 200), export, sanitize |
| FAB global | `bug-reporter-button.*` | Botón flotante en layout |
| En modales | `bug-reporter-dialog-attach.service.ts` + `bug-reporter-in-dialog.component.ts` | Inyecta **Monitor** a la izquierda de `mat-dialog-actions` |
| Detalle | `bug-reporter-detail-dialog.*` | Tabla + secciones + JSON |
| Open helper | `bug-reporter-open.util.ts` | `width: 1320px`, `panelClass: bug-reporter-detail-dialog` |
| Labels UX | `bug-reporter.labels.ts` | Texto visible Monitor / tooltip |

### Por qué no flota sobre el backdrop gris

Intentos con `z-index` alto / Overlay CDK **fallaron**: el FAB queda bajo el backdrop de Material.  
**Solución vigente:** al abrir cualquier `MatDialog`, se inyecta un botón Monitor dentro del panel (`afterOpened` + `createComponent`). El detalle del Monitor **no** se auto-inyecta a sí mismo (`panelClass` `bug-reporter-detail-dialog`).

---

## 3. Reglas de generación del HAR / JSON

Aplicadas en interceptor + `sanitizeCapturedRequest` al exportar:

1. **Headers omitidos** (sin valor para debug): `cache-control`, `expires`, `pragma`.
2. **Headers sensibles** truncados: `authorization`, `cookie`, `set-cookie`, `x-api-key`, `x-auth-token`.
3. **`durationMs`**: solo si duración **> 120 000 ms** (`DURATION_KEEP_THRESHOLD_MS`). Si no, el campo no va en el JSON.
4. Bodies: clone seguro; FormData/Blob → placeholder string.
5. **URL / query:** usar `req.urlWithParams` (no `req.url`). Además `requestParams` con el mapa de `HttpParams` (p. ej. `GET /products/search?query=&page=&size=`).

---

## 4. UI «Ver detalle»

Layout (Ago 2025–08):

- Modal **1320px** (~+20% vs 1100).
- Grid: Peticiones **0.75fr** (−25%) | Editar **1.45fr**.
- Tabla: id, method, status, url, ms, fecha, eliminar.
- Columna **Eliminar**: `position: sticky; right: 28px` (flota sobre scroll horizontal); icono centrado en círculo.
- Editor: checklist de secciones (`requestHeaders`, `requestBody` + claves hijas, `response*`, …) + textarea JSON.
- Toolbar JSON: **Colapsar/Expandir** (indent 2 ↔ una línea) + **Copiar**.
- Acciones: **Guardar al portapapeles y cerrar** (compacta JSON + clipboard + cierra) / Cerrar / borrar sección(es) del borrador.  
  Menú Monitor: Ver detalle · Copiar · Limpiar (sin «Exportar JSON» / `downloadJson`).

---

## 5. Cómo continuar

1. Cambios de captura → `bug-reporter.interceptor.ts` + `sanitizeCapturedRequest`.
2. UX visible → `bug-reporter.labels.ts` + templates FAB / in-dialog.
3. Layout detalle → `bug-reporter-detail-dialog.component.scss` + `bug-reporter-open.util.ts`.
4. No intentar otra vez “FAB por encima del modal” sin evidencia nueva: preferir inyección en actions.

Commit FE de referencia: `f51a8b2` (orígenes + monitor ver detalle).

Última actualización: **2026-08-05**.
