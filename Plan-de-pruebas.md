# Plan de pruebas

## Alcance

El sistema bajo prueba es el servicio Spring Boot de Registraduría. El flujo
crítico cubierto es `POST /register`, que recibe una persona y responde una
clasificación de negocio como `VALID`, `UNDERAGE`, `DEAD` o
`DUPLICATED`.

Se usaron dos scripts k6:

- `register_person_k6.js`: mide rendimiento sobre registros válidos.
- `register_voter_k6.js`: verifica que el cuerpo de la respuesta coincida con
  el resultado de negocio esperado; un `200 OK` por sí solo no basta.

## SLO y criterios de aceptación

| Métrica | Objetivo |
|---|---:|
| p95 de tiempo de respuesta | ≤ 300 ms |
| p99 de tiempo de respuesta | ≤ 800 ms |
| Fallos HTTP | < 1 % |
| Resultado de negocio incorrecto | < 1 % |
| Throughput de referencia | ≥ 100 req/s |

Los *thresholds* están declarados dentro de ambos scripts. Si alguno falla, k6
termina con un código de salida diferente de cero y bloquea el gate de CI.

## Modelo de carga

Las pruebas de personas usan un modelo **cerrado**: se configura la cantidad de
usuarios virtuales (VUs) y el throughput resultante depende de la capacidad del
sistema. El script de votantes también implementa un modelo **abierto**
(`arrival`) de 100 req/s para estudios posteriores; no se usó como evidencia
principal de esta entrega.

| Escenario | Forma | Propósito | Ejecución en esta entrega |
|---|---|---|---|
| Baseline | 20 VUs constantes, 5 min | Establecer referencia | Sí |
| Load | 0→200 VUs en 2 min, 10 min sostenidos, descenso 2 min | Medir carga esperada | Sí |
| Stress | 200→600 VUs en 5 min, 3 min sostenidos, descenso 2 min | Observar degradación bajo presión | Sí |
| Spike | 50→300 VUs y recuperación | Evaluar recuperación ante pico | Implementado, no ejecutado |
| Soak | 100 VUs, 2 h | Buscar degradación o fugas | Implementado, no ejecutado |

No se presentan resultados de spike ni soak porque no se ejecutaron. Esto evita
convertir una definición del script en una medición inexistente.

## Datos, ambiente y riesgos

- Datos sintéticos: `perf/data/persons.csv` y `perf/data/voters.csv`. El
  segundo contiene 512 filas y las seis clases `VALID`, `INVALID`, `UNDERAGE`,
  `INVALID_AGE`, `DEAD` y `DUPLICATED`.
- Parametrización: cada iteración genera IDs únicos por VU e iteración para
  evitar que duplicados contaminen los resultados. Las filas `INVALID`
  conservan un id no positivo y las filas `DUPLICATED` crean su precondición
  dentro de la misma iteración.
- Ambiente: Linux local, Spring Boot, H2 en memoria y k6 en el mismo equipo.
- Observabilidad: Actuator/Micrometer para health, solicitudes HTTP y hilos JVM.
- Riesgo de validez externa: H2 en memoria y la coexistencia de inyector y
  servidor en un mismo equipo no representan una base de datos ni una
  arquitectura de producción. Las cifras se usan para comparar este laboratorio,
  no para prometer capacidad de producción.
