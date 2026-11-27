# CLAUDE.md — Backend POS (`pos-relational-data-service`)

Backend (Spring Boot) de la tienda. **Proyecto ACTIVO**: aquí sí se modifica código en las próximas semanas.

## Stack y arranque

- Java 11 · Spring Boot 2.7.18 · Maven · JPA con `ddl-auto=none` → **el schema es SQL manual** (en `src/main/resources/doc/contextos/database/`).
- Levantar: `mvn spring-boot:run` desde la raíz del repo → puerto dev **`:8088`**.
  - Si `:8088` ya está en uso, ya lo levantó IntelliJ: **no lanzar un segundo `mvn`** (PortInUse).
  - Exit **137/143** = proceso matado (kill/SIGTERM), NO es fallo de compilación.
- BD dev: PostgreSQL `controlneg_rmx_db` · pila v02: `controlneg_rmx_db_v02` (puertos 4220/8288).

## Contexto (leer bajo demanda, no copiar aquí)

| Tarea | Leer primero |
|---|---|
| Arranque de chat / mapa del sistema | `src/main/resources/doc/contextos/AI-ONBOARDING-basic.md` |
| Finanzas (orígenes / ledger / egresos / cierre / reset) | `src/main/resources/doc/contextos/AI-HANDOFF-FINANZAS-2026-08.md` |
| Monitor / HAR / Ver detalle | `src/main/resources/doc/contextos/AI-HANDOFF-MONITOR-2026-08.md` |
| Nuevas migraciones de BD | `src/main/resources/doc/contextos/database/` (SQL `NN_…`; cada cambio de schema = migración nueva) |
| Logs → InfluxDB | `src/main/resources/doc/contextos/AI-CONTEXT.md` |
| Multiuso / endpoints | `info.md` (raíz), `HELP.md`, `src/main/resources/doc/install.md` |

## Reglas del repo

- No `git reset --hard`, no force-push, **no commitear sin pedido explícito**.
- Reset de datos de prueba: **siempre** el script v2 (`prompts-general-pos/apply-reset-tablas-financieras-transaccionales.sh`), con Auto-commit ON en DBeaver; luego logout + login admin (modal base inicial).
- **BD:** cualquier cambio de schema se entrega como **migración nueva** (SQL `NN_…` en `doc/contextos/database/`); nunca `ddl-auto` (es `none`).
- Los repos hermanos (front, security, smtp, puente, launcher, `prompts-general-pos`) **no se modifican** salvo pedido explícito; se usan solo como contexto.

## Estilo (eficiencia de tokens)

- **No saludes**; no abras con "Claro/Perfecto/Listo".
- **Solo responde lo pedido**, directo y corto (bullets); no expliques el código ni el diff.
- No re-leas sin cambio; no adivines APIs/versiones — verifica leyendo.
- Al terminar: 1 línea de estado si aporta. Dato faltante → 1 pregunta concisa.