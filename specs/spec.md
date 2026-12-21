# Especificacion del API de incidencias

## Alcance

El equipo necesita una API local para registrar, consultar y resolver incidencias ficticias.
No se requiere interfaz HTML; Swagger `/docs` sera la interfaz de demostracion.
La API no tiene autenticacion y solo debe usarse en un puerto privado.

## Usuarios y historias

### US-01 - Registrar una incidencia

Como operador local, quiero crear una incidencia para guardar su estado inicial.

**Contrato:**
- Metodo y ruta: `POST /tickets`
- Cuerpo JSON:
  - `title`: cadena obligatoria de 1 a 120 caracteres, sin ser solo espacios en blanco.
  - `description`: cadena obligatoria de 1 a 1000 caracteres.
  - `priority`: uno de `low`, `medium`, `high`.
- Respuesta exitosa: `201` con el registro creado.
- El registro creado debe incluir un identificador y `status: "open"`.

**Criterios verificables:**
1. Una solicitud valida devuelve `201`, un identificador existente y `status: "open"`.
2. Una solicitud con `title` vacio, solo espacios o mas de 120 caracteres devuelve `422`.
3. Una solicitud con `description` vacia o mas de 1000 caracteres devuelve `422`.
4. Una solicitud con una prioridad distinta de `low`, `medium`, `high` devuelve `422`.
5. Un campo obligatorio ausente devuelve `422`.

### US-02 - Consultar incidencias

Como operador local, quiero consultar todas las incidencias o una incidencia concreta.

**Contrato:**
- `GET /tickets` devuelve la lista de incidencias.
- `GET /tickets/{id}` devuelve la incidencia solicitada.
- Una incidencia inexistente devuelve `404`.

**Criterios verificables:**
1. `GET /tickets` devuelve `200` y una lista vacia antes de registrar incidencias.
2. Tras registrar incidencias, `GET /tickets` devuelve todas ellas con sus datos persistidos.
3. `GET /tickets/{id}` devuelve `200` y coincide con el registro creado para un identificador existente.
4. `GET /tickets/{id}` devuelve `404` para un identificador inexistente.
5. Las rutas permanecen operativas sin autenticacion.

### US-03 - Cambiar el estado de una incidencia

Como operador local, quiero resolver o hacer avanzar una incidencia y conservar su historial de cambios.

**Contrato:**
- Metodo y ruta: `PATCH /tickets/{id}/status`
- Cuerpo JSON:
  - `status`: uno de `open`, `in_progress`, `resolved`.
- Respuesta exitosa: `200` con el registro actualizado.
- Una incidencia inexistente devuelve `404`.
- Toda transicion aceptada se registra en una tabla de auditoria.

**Criterios verificables:**
1. Cambiar una incidencia existente a `in_progress` o `resolved` devuelve `200` con el estado solicitado.
2. Los estados distintos de `open`, `in_progress`, `resolved` producen `422`.
3. Cambiar el estado de un identificador inexistente devuelve `404`.
4. Cada transicion aceptada crea exactamente un registro de auditoria con el identificador de incidencia y los estados anterior y nuevo.
5. Si falla la actualizacion o la auditoria, la transicion no se aplica parcialmente.

## Reglas comunes

- Las entradas invalidas se responden con `422`.
- Las respuestas no deben exponer trazas internas ni datos sensibles.
- Las operaciones SQLite deben usar consultas parametrizadas.
- No se almacena PII ni secretos.
- La auditoria debe cubrir cada cambio de estado aceptado.
- La configuracion de base de datos de prueba debe permitirse mediante `TICKET_DB`.
- El servicio se considera una demostracion local, no un sistema autenticado de produccion.

## Criterios globales de aceptacion

- Las tres historias US-01 a US-03 estan implementadas segun su contrato.
- El comportamiento puede verificarse con pruebas aisladas sobre una base temporal.
- Swagger `/docs` muestra las operaciones requeridas.
- El proyecto cumple la politica SEC-01: validacion, SQL parametrizado, sin PII ni secretos, sin puertos publicos y auditoria de cambios de estado.

## Criterios fuera de alcance

- No se requiere interfaz HTML adicional.
- No se implementa autenticacion ni autorizacion.
- No se implementa despliegue publico ni persistencia distinta de SQLite.



Estado: aprobada para el laboratorio