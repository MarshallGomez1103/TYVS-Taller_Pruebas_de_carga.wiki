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

## OBS-01 — Percentiles del servidor sin resolución útil

Aunque Actuator expuso conteos y máximos, la exportación Prometheus no produjo
percentiles de servidor utilizables durante la medición. Este hallazgo no
invalida los resultados de k6, pero limita el diagnóstico cuantitativo entre
latencia de cliente y latencia interna.

**Estado:** abierto como mejora de observabilidad. La acción pendiente es
calibrar los buckets/histogramas de `http.server.requests` y validar la
resolución en una corrida corta y aislada.
