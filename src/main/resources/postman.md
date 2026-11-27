
Obtiene una sesión activa por id para el usuario autenticado (resuelve usuario desde token). Requiere `Authorization: Bearer`.

- Método: GET
- URL: `http://localhost:8080/sesiones/{id}`
- Headers:
  - Authorization: Bearer `<token>`

Ejemplo curl:
```
curl 'http://localhost:8080/sesiones/10' \
  -H 'Authorization: Bearer <token>'
```

# SesionController – PUT /sesiones/{id}

Actualiza los datos de una sesión activa del usuario autenticado. Requiere `Authorization: Bearer` y body `SesionDto`.

- Método: PUT
- URL: `http://localhost:8080/sesiones/{id}`
- Headers:
  - Content-Type: application/json
  - Authorization: Bearer `<token>`
- Body (JSON):
```
{
  "cookie": "nueva",
  "ultimoTicketId": 77
}
```

Ejemplo curl:
```
curl -X PUT 'http://localhost:8080/sesiones/10' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <token>' \
  -d '{
        "cookie": "nueva",
        "ultimoTicketId": 77
      }'
```

# SesionController – DELETE /sesiones/{id}

Elimina (soft-delete) una sesión del usuario autenticado (resuelve usuario por token). Requiere `Authorization: Bearer`. Internamente marca `esActivo = false` y setea `fecha_fin` con la fecha y hora actual.

- Método: DELETE
- URL: `http://localhost:8080/sesiones/{id}`
- Headers:
  - Authorization: Bearer `<token>`

Ejemplo curl:
```
curl -X DELETE 'http://localhost:8080/sesiones/10' \
  -H 'Authorization: Bearer <token>'
```

Respuestas posibles:
- 204 No Content: eliminado (marcado inactivo) correctamente.
- 404 Not Found: no existe una sesión activa con ese `id` que pertenezca al usuario autenticado.

Ejemplo adicional (con variable de entorno de Postman):
```
curl -X DELETE '{{baseUrl}}/sesiones/{{sesionId}}' \
  -H 'Authorization: Bearer {{access_token}}'
```

# SesionController – GET /sesiones/usuario/todas

Lista todas las sesiones del usuario autenticado (activas e inactivas). El usuario se resuelve a partir del token. Requiere `Authorization: Bearer`.

- Método: GET
- URL: `http://localhost:8080/sesiones/usuario/todas`
- Headers:
  - Authorization: Bearer `<token>`

Ejemplo curl:
```
curl 'http://localhost:8080/sesiones/usuario/todas' \
  -H 'Authorization: Bearer <token>'
```
