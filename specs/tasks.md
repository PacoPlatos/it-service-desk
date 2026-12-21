# Tareas

## US-01 - Crear incidencias

- [ ] **T01.1** Definir la entrada y respuesta de `POST /tickets`.
  - **Verificacion:** el contrato usa `title`, `description`, `priority`, devuelve `201`, `id` y `status: "open"`.
- [ ] **T01.2** Validar titulo, descripcion y prioridad.
  - **Verificacion:** vacios, longitud excedida y prioridad desconocida producen `422`.
- [ ] **T01.3** Persistir una incidencia con estado inicial `open`.
  - **Verificacion:** el registro reaparece por US-02 y mantiene los datos enviados.
- [ ] **T01.4** Aplicar el manejo seguro de errores y SQL parametrizado.
  - **Verificacion:** entradas invalidas no exponen trazas y no alteran datos.

## US-02 - Consultar incidencias

- [ ] **T02.1** Implementar la lista `GET /tickets`.
  - **Verificacion:** devuelve `200` y una lista, vacia o con los registros persistidos.
- [ ] **T02.2** Implementar `GET /tickets/{id}`.
  - **Verificacion:** existente devuelve `200`; inexistente devuelve `404`.
- [ ] **T02.3** Aislar las consultas mediante una base temporal.
  - **Verificacion:** dos ejecuciones con bases distintas no comparten incidencias.

## US-03 - Cambiar estado y auditar

- [ ] **T03.1** Definir la entrada y respuesta de `PATCH /tickets/{id}/status`.
  - **Verificacion:** estados validos producen `200` y el estado actualizado; `404` para id inexistente.
- [ ] **T03.2** Validar el enum `open`, `in_progress`, `resolved`.
  - **Verificacion:** cualquier otro valor devuelve `422`.
- [ ] **T03.3** Registrar la transicion en la tabla de auditoria.
  - **Verificacion:** cada cambio aceptado registra incidencia, estado anterior y estado nuevo.
- [ ] **T03.4** Hacer atomica la actualizacion y la auditoria.
  - **Verificacion:** fallo de cualquiera de las operaciones no deja cambios parciales.

## QA y seguridad

- [ ] **T04.1** Crear pruebas positivas y negativas de US-01.
  - **Verificacion:** pytest pasa para datos validos, campos ausentes y limites.
- [ ] **T04.2** Crear pruebas positivas y negativas de US-02.
  - **Verificacion:** pytest pasa para lista, registro existente y registro inexistente.
- [ ] **T04.3** Crear pruebas positivas y negativas de US-03.
  - **Verificacion:** pytest pasa para estados validos, enum invalido, 404 y auditoria.
- [ ] **T04.4** Ejecutar ruff y pytest con cobertura.
  - **Verificacion:** no hay errores de lint ni fallos pytest.
- [ ] **T04.5** Revisar SEC-01.
  - **Verificacion:** validacion presente, SQL parametrizado, sin PII/secretos, errores seguros y auditoria activa.
