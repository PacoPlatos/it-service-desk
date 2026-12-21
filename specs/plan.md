# Plan

## Objetivo

Entregar una API local de incidencias que cumpla las historias US-01 a US-03 y la politica SEC-01,
sin interfaz HTML adicional y sin modificar la configuracion de gobierno.

## Secuencia recomendada

1. **Diseno e contrato**
   - Confirmar los modelos de solicitud y respuesta de US-01 a US-03.
   - Definir la persistencia SQLite y el aislamiento de pruebas mediante `TICKET_DB`.
   - Resultado: [specs/spec.md](specs/spec.md) aprobado.

2. **Implementacion US-01 y US-02**
   - Crear `POST /tickets`, `GET /tickets` y `GET /tickets/{id}`.
   - Aplicar validacion de titulo, descripcion y prioridad.
   - Usar SQL parametrizado y errores sin trazas.

3. **QA inicial de US-01 y US-02**
   - Probar bases temporales, entradas invalidas y respuestas `404`.
   - Ejecutar ruff y pytest con cobertura.

4. **Implementacion US-03**
   - Crear `PATCH /tickets/{id}/status`.
   - Validar el enum de estado.
   - Registrar el cambio de estado en auditoria dentro de la misma transaccion.

5. **Verificacion final y revision SEC-01**
   - Ejecutar las pruebas dirigidas y completas.
   - Confirmar consultas parametrizadas, ausencia de PII/secretos y auditoria completa.
   - Mantener el servicio en uso local sin publicar puertos.

## Estrategia de pruebas

- Base SQLite temporal por ejecucion o caso de prueba.
- Pruebas positivas y negativas por historia.
- Pruebas de persistencia y aislamiento, sin datos personales.
- Verificacion de atomocidad entre el cambio de estado y la auditoria.

## Riesgos y mitigaciones

- **Datos de prueba mezclados:** usar `TICKET_DB` y bases temporales.
- **SQL inseguro:** usar exclusivamente consultas parametrizadas.
- **Actualizacion sin auditoria:** aplicar estado y auditoria en una transaccion.
- **Exposicion accidental:** no publicar puertos y no devolver excepciones internas.

## Criterios de salida

- Todas las tareas de [tasks.md](tasks.md) tienen evidencia verificable.
- Las pruebas US-01 a US-03 pasan.
- No quedan cambios parciales o trazas internas en los flujos definidos.
