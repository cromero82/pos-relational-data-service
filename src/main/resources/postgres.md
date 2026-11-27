# Scripts Postgres – Tabla sesion

## Alter Table: agregar columnas fecha_inicio y fecha_fin

```
ALTER TABLE sesion
    ADD COLUMN fecha_inicio TIMESTAMP,
    ADD COLUMN fecha_fin TIMESTAMP;
```

Notas:
- `TIMESTAMP` permite guardar fecha y hora (sin zona horaria). Si prefieres con zona horaria, usa `TIMESTAMPTZ`.

## Create Table: definición completa incluyendo nuevas columnas

```
CREATE TABLE sesion (
    id BIGSERIAL PRIMARY KEY,
    cookie VARCHAR(255),
    ultimo_ticket_id BIGINT,
    user_id UUID,
    fecha_inicio TIMESTAMP,
    fecha_fin TIMESTAMP,
    es_activo BOOLEAN
);
```

Notas:
- Ajusta `NOT NULL` o valores por defecto según tus reglas de negocio (por ejemplo, `fecha_inicio TIMESTAMP DEFAULT NOW()`).

## Alter Table: agregar columna es_activo

```
ALTER TABLE sesion
    ADD COLUMN es_activo BOOLEAN;
```

## Create Table: definición completa (incluye fecha_inicio, fecha_fin y es_activo)

```
CREATE TABLE sesion (
    id BIGSERIAL PRIMARY KEY,
    cookie VARCHAR(255),
    ultimo_ticket_id BIGINT,
    user_id UUID,
    fecha_inicio TIMESTAMP,
    fecha_fin TIMESTAMP,
    es_activo BOOLEAN
);
```