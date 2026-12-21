# Work Routing

Squad coordina el trabajo y selecciona especialistas según el objetivo, los archivos y sus charters. No es necesario nombrar a una persona en cada petición.

## Routing Table

| Patrón o tipo de tarea | Responsable | Motivo |
|---|---|---|
| `tests/**`, `test/**`, `__tests__/**`, `*.test.*`, `*.spec.*` | Tester | Pruebas y regresiones. |
| `README*`, `docs/**`, guías o texto dirigido al usuario | Producto/Documentación | Claridad, alcance y documentación. |
| Requisitos ambiguos, definición de alcance o criterios de aceptación | Producto/Documentación | Acordar qué significa terminar antes de implementar. |
| Autenticación, autorización, secretos, validación de entradas o datos sensibles | Seguridad | Revisar riesgos y límites de datos de forma defensiva. |
| Petición explícita de revisión o revisión final de cambios | Revisor | Evaluación independiente; solo informa, no modifica. |
| Implementación, corrección de errores o refactorización | Desarrollador | Trabajo general de código. |

## Reglas

- Si una tarea cubre varias áreas, Squad asigna un responsable principal y añade solo la colaboración necesaria (por ejemplo, Tester o Seguridad).
- Los cambios de código pasan por pruebas apropiadas; no afirmes que se ejecutaron si no hay evidencia de ejecución.
- Para tareas de seguridad, limita la revisión al código y entorno autorizados del proyecto; reporta evidencia y mitigaciones, no intentes acceder a sistemas externos.
- Si ninguna regla encaja, Squad aclara el alcance o deriva al Desarrollador para triage.
