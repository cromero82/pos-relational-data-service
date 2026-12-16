# Cuándo se solicite crear un nuevo controlador para una nueva entidad en base de datos este debe contener:
Clase controlador (controller)
Iterfaz servicio (Service)
Implementación de la clase de servicio (Service Impl)
Clase Repositorio (repository)
Clase entity

## RULES
    - nunca implementar lógica de negocio en el controlador
    - en las clases de Teo o clases entitY usar siempre que sea recomendado el patrón Builder (LOMBOK)
    - utilizar logs (slf4j) para la mayoría de las acciones en el servicio, especialmente cuando hay errores,
        De momento no hay información sensible muestra data sobre lo que es este ejecutando

## Archivo postman-endpoints.md
    - cuándo se generen un nuevo controlador, o se hagan cambios en un controlador existente
        Se debe actualizar el archivo postman-endpoint.md 