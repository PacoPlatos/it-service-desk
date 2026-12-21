# Estado
Objetivo: API local para registrar, consultar y resolver incidencias.
Especificación: aprobada en specs/spec.md.
Issues: US-01 Alta #6; US-02 Consulta #7; US-03 Estado y auditoría #8.
Completado: infraestructura.
Decisiones: SQLite; sin autenticación; TICKET_DB; auditoría transaccional.
US-01: POST /tickets; validar campos; responder 201 con ID y status "open".
Pruebas: pendientes; cubrir éxito, límites, entradas inválidas y campos ausentes.
Validación: base temporal; verificar 422, SQL parametrizado, SEC-01 y Swagger /docs.
Pendiente: implementación y pruebas.
Próximo paso: implementar US-01 según specs/spec.md.
