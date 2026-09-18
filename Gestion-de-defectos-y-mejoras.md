# Gestión de defectos y mejoras

El registro completo está versionado en
[`defectos.md`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_de_carga/blob/master/defectos.md).

## PERF-01 — Conexiones JDBC sin reutilización

Antes de la mejora, el repositorio creaba una conexión con
`DriverManager.getConnection(...)` por operación. Bajo concurrencia esto
agregaba trabajo repetido de apertura y cierre de conexiones.

La corrección incorporó HikariCP 5.1.0 y un `HikariDataSource` con máximo 20
conexiones. La prueba load se repitió sin cambiar el escenario y mostró:

- p95: 11.182 ms → 8.507 ms (−23.92 %).
- p99: 25.588 ms → 12.567 ms (−50.89 %).
- Throughput: 27,911.30 → 36,698.65 req/s (+31.48 %).
- Errores HTTP y de negocio: 0 % antes y después.

**Estado:** resuelto y verificado con `mvn clean verify`, health, una
solicitud válida y la corrida load posterior al cambio.

## OBS-01 — Resolución de percentiles del servidor

El valor mínimo anterior concentraba la mayor parte de las respuestas de H2 en
el primer intervalo. Al configurar un mínimo de 1 µs y máximo de 1 s, una
corrida limpia permitió comparar p95 de k6 = 1.383 ms con p95 de Actuator =
0.425 ms. La diferencia fue de 0.958 ms y no hubo saturación en la corrida
corta.

**Estado:** resuelto y verificado. El detalle está en
[`observability-ci.md`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_de_carga/blob/master/perf/results/observability-ci.md).
