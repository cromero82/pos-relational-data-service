# Historial Recibo API

## Search Historial Recibos (Paginated)

This endpoint allows for paginated searching of `HistorialRecibo` records. You can optionally filter by date and estadoId.

### Parameters
*   `fecha` (optional): The date to filter by in `YYYY-MM-DD` format.
*   `estadoId` (optional): The ID of the estado to filter by. If `0` is provided, no filter is applied.
*   `page`: The page number to retrieve (0-indexed).
*   `size`: The number of items per page.
*   `sort`: The sorting criteria in the format `property,asc|desc`.

### Search all (with default pagination)

```bash
curl -X GET 'http://localhost:8080/historial-recibos/search'
```

### Search with pagination

```bash
curl -X GET 'http://localhost:8080/historial-recibos/search?page=0&size=10&sort=fechaCreacion,desc'
```

### Search by date

```bash
curl -X GET 'http://localhost:8080/historial-recibos/search?fecha=2023-10-28'
```

### Search by date with pagination

```bash
curl -X GET 'http://localhost:8080/historial-recibos/search?fecha=2023-10-28&page=1&size=5'
```

### Search by estadoId

```bash
curl -X GET 'http://localhost:8080/historial-recibos/search?estadoId=1'
```

### Search by date, estadoId, and pagination

```bash
curl -X GET 'http://localhost:8080/historial-recibos/search?fecha=2023-10-28&estadoId=1&page=0&size=5&sort=total,asc'
```

# Historial Recibo Detalle API

## Get all by Historial Recibo ID

This endpoint retrieves all `HistorialReciboDetalle` records for a given `reciboId`.

```bash
curl -X GET 'http://localhost:8080/historial-recibo-detalles?reciboId=1'
```

# Estado Recibo API

## Get all Estado Recibos

This endpoint retrieves all `EstadoRecibo` records.

```bash
curl -X GET 'http://localhost:8080/estado-recibos'
```

# Edicion Recibo Detalle API

## Get all by Edicion Recibo ID

This endpoint retrieves all `EdicionReciboDetalle` records for a given `reciboId`.

```bash
curl -X GET 'http://localhost:8080/edicion-recibo-detalles?reciboId=1'
```

# Historial Recibo Controller

## Update Historial Recibo (Standard Update)

This endpoint updates an existing `HistorialRecibo` record with standard field changes.

```bash
curl -X PUT 'http://localhost:8080/historial-recibos/1?sesionId=123' \
-H 'Content-Type: application/json' \
-d '{
    "clienteId": 1,
    "estadoId": 2,
    "metodoPagoId": 1,
    "total": 200.50
}'
```

## Move Historial Recibo to Edition

This endpoint moves a `HistorialRecibo` to the active `Recibo` tables for editing. This is triggered by setting `estadoId` to `4` (EDICION).

```bash
curl -X PUT 'http://localhost:8080/historial-recibos/1?sesionId=123' \
-H 'Content-Type: application/json' \
-d '{
    "estadoId": 4
}'
```

# Sesion Controller

## Update Sesion

This endpoint updates an existing `Sesion` record.

```bash
curl -X PUT 'http://localhost:8080/sesiones/1' \
-H 'Content-Type: application/json' \
-d '{
    "cookie": "some-long-cookie-string",
    "ultimoTicketId": 50
}'
```

# Ventas Tipo API

## Create Venta Tipo

```bash
curl -X POST 'http://localhost:8080/ventas-tipo' \
-H 'Content-Type: application/json' \
-d '{
    "metodoPagoId": 1,
    "fecha": "2023-11-25",
    "total": 150.75
}'
```

## Get All Ventas Tipo

```bash
curl -X GET 'http://localhost:8080/ventas-tipo'
```

## Get Venta Tipo by ID

```bash
curl -X GET 'http://localhost:8080/ventas-tipo/1'
```

## Update Venta Tipo

```bash
curl -X PUT 'http://localhost:8080/ventas-tipo/1' \
-H 'Content-Type: application/json' \
-d '{
    "metodoPagoId": 2,
    "fecha": "2023-11-26",
    "total": 250.00
}'
```

## Delete Venta Tipo

```bash
curl -X DELETE 'http://localhost:8080/ventas-tipo/1'
```

## Find by Fecha

```bash
curl -X GET 'http://localhost:8080/ventas-tipo/by-fecha?fecha=2023-11-25'
```

## Find by Fecha Range

```bash
curl -X GET 'http://localhost:8080/ventas-tipo/by-fecha-range?fechaInicio=2023-11-01&fechaFin=2023-11-30'
```
