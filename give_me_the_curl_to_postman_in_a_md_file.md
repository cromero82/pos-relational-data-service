### Recibos API – cURL examples (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Create recibo (sesionId required by your business flow in some endpoints; here it is optional but recommended to include)
```bash
curl -X POST "http://localhost:8080/recibos" \
  -H "Content-Type: application/json" \
  -d '{
        "sesionId": 1,
        "clienteId": 1,
        "estadoId": 2,
        "total": 0
      }'
```

- Create recibo (also accepts key "sessionId" thanks to JsonAlias)
```bash
curl -X POST "http://localhost:8080/recibos" \
  -H "Content-Type: application/json" \
  -d '{
        "sessionId": 1,
        "clienteId": 1,
        "estadoId": 2,
        "total": 0
      }'
```

- List recibos
```bash
curl -X GET "http://localhost:8080/recibos"
```

- Get recibo by id
```bash
curl -X GET "http://localhost:8080/recibos/1"
```

- Update recibo (includes sesionId)
```bash
curl -X PUT "http://localhost:8080/recibos/1" \
  -H "Content-Type: application/json" \
  -d '{
        "clienteId": 1,
        "estadoId": 2,
        "metodoPagoId": null,
        "sesionId": 1,
        "total": 0
      }'
```

Notes:
- The API accepts either "sesionId" or "sessionId" in JSON bodies for Recibo and HistorialRecibo.
- If you set estadoId to a terminal state (e.g., PAGADO or ANULADO), the Recibo will be moved to HistorialRecibo and the original Recibo deleted.
- Import into Postman: use Import → Raw text and paste any of the commands above.


### Recibo Detalles API – cURL examples (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Create recibo detalle
```bash
curl -X POST "http://localhost:8080/recibo-detalles" \
  -H "Content-Type: application/json" \
  -d '{
        "reciboId": 1,
        "productoId": 10,
        "cantidad": 2,
        "subtotal": 19.98
      }'
```

- List recibo detalles
```bash
curl -X GET "http://localhost:8080/recibo-detalles"
```

- Get recibo detalles by reciboId
```bash
curl -X GET "http://localhost:8080/recibo-detalles/recibo/1"
```

- Get recibo detalle by id
```bash
curl -X GET "http://localhost:8080/recibo-detalles/1"
```

- Update recibo detalle
```bash
curl -X PUT "http://localhost:8080/recibo-detalles/1" \
  -H "Content-Type: application/json" \
  -d '{
        "reciboId": 1,
        "productoId": 10,
        "cantidad": 3,
        "subtotal": 29.97
      }'
```

- Delete recibo detalle
```bash
curl -X DELETE "http://localhost:8080/recibo-detalles/1"
```

Notes:
- Field names match the JSON properties of the ReciboDetalle entity (reciboId, productoId, cantidad, subtotal).
- Import into Postman: use Import → Raw text and paste any of the commands above.


### Ticket–Recibo API – cURL examples (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Create ticket–recibo link
```bash
curl -X POST "http://localhost:8080/ticket-recibos" \
  -H "Content-Type: application/json" \
  -d '{
        "ticketId": 1,
        "reciboId": 1
      }'
```

- List ticket–recibo links
```bash
curl -X GET "http://localhost:8080/ticket-recibos"
```

- Get ticket–recibo by id
```bash
curl -X GET "http://localhost:8080/ticket-recibos/1"
```

- Get or create ticket–recibo by ticketId (will create a new Recibo and link if none exists) – requires sessionId
```bash
curl -X GET "http://localhost:8080/ticket-recibos/ticket/123?sessionId=1"
```

- Update ticket–recibo
```bash
curl -X PUT "http://localhost:8080/ticket-recibos/1" \
  -H "Content-Type: application/json" \
  -d '{
        "ticketId": 2,
        "reciboId": 1
      }'
```

- Delete ticket–recibo
```bash
curl -X DELETE "http://localhost:8080/ticket-recibos/1"
```

Notes:
- The pair (ticketId, reciboId) is unique. Creating a duplicate pair will result in a database constraint error.
- For GET /ticket-recibos/ticket/{ticketId}, the query parameter sessionId is REQUIRED and its value is saved into the new Recibo as sesion_id.
- Import into Postman: use Import → Raw text and paste any of the commands above.


### Historial de Producto API – cURL examples (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Create historial de producto
```bash
curl -X POST "http://localhost:8080/historial-productos" \
  -H "Content-Type: application/json" \
  -d '{
        "productoId": 10,
        "evento": "CAMBIO_PRECIO",
        "precio": 12.50,
        "activo": true
      }'
```

- List historial de producto
```bash
curl -X GET "http://localhost:8080/historial-productos"
```

- Get historial de producto by id
```bash
curl -X GET "http://localhost:8080/historial-productos/1"
```

- Update historial de producto
```bash
curl -X PUT "http://localhost:8080/historial-productos/1" \
  -H "Content-Type: application/json" \
  -d '{
        "productoId": 10,
        "evento": "AJUSTE_MANUAL",
        "precio": 11.99,
        "activo": false
      }'
```

- Delete historial de producto
```bash
curl -X DELETE "http://localhost:8080/historial-productos/1"
```

Notes:
- `productoId` may be null per the table definition, but typically should reference an existing `producto.id`.
- `fechaCreacion` is generated by the DB/ORM and returned by the API; you don’t need to send it.
- Import into Postman: use Import → Raw text and paste any of the commands above.


### Migration – ventasYa CSV upload (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Import products from ventasYa CSV
```bash
curl -X POST "http://localhost:8080/migrations/ventasya?eventName=IMPORT_VENTASYA" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@src/main/resources/static/INVENTARIO_OCTUBRE_10.csv"
```

Response example:
```json
{
  "created": 123,
  "skipped": 45,
  "duplicates": 10,
  "errors": 0,
  "messages": [
    "Line 2: invalid barcode 'ALQURIA 200ML'",
    "Line 15: duplicate barcode '7701021114136' – skipped"
  ]
}
```

Notes:
- Barcode must be 13 digits to be imported; otherwise the row is skipped.
- Only columns used: Codigo, Descripcion, Precio Costo, Precio Venta. Others are ignored.
- A HistorialProducto entry is created for each inserted product with the provided `eventName`, `activo=true`, and `precio` from the product’s `precio`.


### Tickets API – cURL examples (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Get tickets by sessionId
```bash
curl -X GET "http://localhost:8080/tickets/session/123"
```

Notes:
- Replace 123 with your actual sessionId.
- Import into Postman: use Import → Raw text and paste the command above.



### Métodos de Pago API – cURL examples (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- List all métodos de pago
```bash
curl -X GET "http://localhost:8080/metodos-pago"
```


### Tickets API – Delete ticket (cascading) – cURL example

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Delete a ticket by id (will also remove related links and maybe the recibo)
```bash
curl -X DELETE "http://localhost:8080/tickets/123"
```

Notes:
- This will first delete rows in ticket_recibo for the given ticket_id.
- For each linked recibo, if its estado is "pendiente pago" (ReciboEstado.PENDIENTE_PAGO = 1), that recibo will also be deleted.
- Finally, the ticket itself is deleted. Replace 123 with your actual ticket id.
- Import into Postman: use Import → Raw text and paste the command above.


### Historial Recibo API – cURL examples (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Create historial recibo
```bash
curl -X POST "http://localhost:8080/historial-recibos" \
  -H "Content-Type: application/json" \
  -d '{
        "clienteId": 1,
        "estadoId": 1,
        "metodoPagoId": null,
        "sesionId": 1,
        "total": 0.00
      }'
```

- Quick add historial recibo (defaults estado to PAGADO). Also auto-creates/relates a VARIOSPROD line item in historial_recibo_detalle with subtotal equal to the total sent here.
```bash
curl -X POST "http://localhost:8080/historial-recibos/addquickRecibo" \
  -H "Content-Type: application/json" \
  -d '{
        "clienteId": 1,
        "metodoPagoId": 2,
        "sesionId": 1,
        "total": 15.25
      }'
```
> Notes for addquickRecibo:
> - If a product with codigo_barras = "VARIOSPROD" does not exist, it will be created automatically with nombre = "N-PRODUCTOS" and precio = 0.
> - Then a HistorialReciboDetalle is inserted with productoId = VARIOSPROD.id, cantidad = 1, and subtotal = the same value as the HistorialRecibo.total you provided.

- List historial recibos
```bash
curl -X GET "http://localhost:8080/historial-recibos"
```

- Get historial recibo by id
```bash
curl -X GET "http://localhost:8080/historial-recibos/1"
```

- Update historial recibo
```bash
curl -X PUT "http://localhost:8080/historial-recibos/1" \
  -H "Content-Type: application/json" \
  -d '{
        "clienteId": 1,
        "estadoId": 2,
        "metodoPagoId": 3,
        "total": 25.50
      }'
```

- Delete historial recibo
```bash
curl -X DELETE "http://localhost:8080/historial-recibos/1"
```

Notes:
- fechaCreacion is generated by the DB/ORM and returned by the API; you don’t need to send it.


### Historial Recibo Detalle API – cURL examples (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Create historial recibo detalle
```bash
curl -X POST "http://localhost:8080/historial-recibo-detalles" \
  -H "Content-Type: application/json" \
  -d '{
        "reciboId": 1,
        "productoId": 10,
        "cantidad": 2,
        "subtotal": 19.98
      }'
```

- List historial recibo detalles
```bash
curl -X GET "http://localhost:8080/historial-recibo-detalles"
```

- Get historial recibo detalle by id
```bash
curl -X GET "http://localhost:8080/historial-recibo-detalles/1"
```

- Get historial recibo detalles by reciboId
```bash
curl -X GET "http://localhost:8080/historial-recibo-detalles/recibo/1"
```

- Update historial recibo detalle
```bash
curl -X PUT "http://localhost:8080/historial-recibo-detalles/1" \
  -H "Content-Type: application/json" \
  -d '{
        "reciboId": 1,
        "productoId": 10,
        "cantidad": 3,
        "subtotal": 29.97
      }'
```

- Delete historial recibo detalle
```bash
curl -X DELETE "http://localhost:8080/historial-recibo-detalles/1"
```

Notes:
- Field names match the JSON properties of the HistorialReciboDetalle entity (reciboId, productoId, cantidad, subtotal).
- Import into Postman: use Import → Raw text and paste any of the commands above.



### Flujo de Dinero API – cURL examples (importable in Postman)

Base URL: adjust host/port to your runtime (e.g., http://localhost:8080)

- Create flujo de dinero
```bash
curl -X POST "http://localhost:8080/flujos-dinero" \
  -H "Content-Type: application/json" \
  -d '{
        "fecha": "2025-11-16",
        "tipoId": 1,
        "total": 100.50,
        "userId": 42
      }'
```

- List flujos de dinero
```bash
curl -X GET "http://localhost:8080/flujos-dinero"
```

- Get flujo de dinero by id
```bash
curl -X GET "http://localhost:8080/flujos-dinero/1"
```

- Update flujo de dinero
```bash
curl -X PUT "http://localhost:8080/flujos-dinero/1" \
  -H "Content-Type: application/json" \
  -d '{
        "fecha": "2025-11-17",
        "tipoId": 2,
        "total": 75.00,
        "userId": 99
      }'
```

- Delete flujo de dinero
```bash
curl -X DELETE "http://localhost:8080/flujos-dinero/1"
```

- List by exact date
```bash
curl -X GET "http://localhost:8080/flujos-dinero/by-date?fecha=2025-11-16"
```

- List by date range (inclusive)
```bash
curl -X GET "http://localhost:8080/flujos-dinero/range?from=2025-11-01&to=2025-11-30"
```

- Search by string dates (yyyy-MM-dd)
```bash
curl -X GET "http://localhost:8080/flujos-dinero/searchAllDates?dateInit=2025-11-01&dateEnd=2025-11-30"
```

- Search by relative period
```bash
# Last 4 weeks (from today minus 4 weeks to today)
curl -X GET "http://localhost:8080/flujos-dinero/searchByWeeks?x=4x"

# Last 2 months (from today minus 2 months to today)
curl -X GET "http://localhost:8080/flujos-dinero/searchByWeeks?x=2m"
```

```bash
curl -X GET 'http://localhost:8080/historial-recibos/total-by-date?fecha=2023-10-27'
```

Notes:
- fecha format is yyyy-MM-dd and stores only the date (no time).
- tipoId is a small integer (e.g., 1 for ingreso, 2 for egreso). The mapping uses an integer field.
- total is numeric(10,2) in DB and should be sent as a number, not a quoted string.
- userId is optional and can be null.
- Import into Postman: use Import → Raw text and paste any of the commands above.
