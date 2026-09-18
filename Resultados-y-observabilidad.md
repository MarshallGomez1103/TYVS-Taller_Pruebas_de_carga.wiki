# Resultados y observabilidad

## Matriz de rendimiento

| Escenario | Peticiones | Throughput | p50 | p95 | p99 | HTTP fallido | Negocio incorrecto | SLO |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Baseline personas | 6,584,586 | 21,948.33 req/s | 0.587 ms | 1.512 ms | 5.081 ms | 0 % | 0 % | Cumple |
| Baseline votantes | 59,119 | 197.00 req/s | 0.664 ms | 1.057 ms | 4.871 ms | 0 % | 0 % | Cumple |
| Load sin pool | 23,445,502 | 27,911.30 req/s | — | 11.182 ms | 25.588 ms | 0 % | 0 % | Cumple |
| Load con pool | 30,826,884 | 36,698.65 req/s | — | 8.507 ms | 12.567 ms | 0 % | 0 % | Cumple |
| Stress con pool | 22,418,926 | 37,364.84 req/s | 8.999 ms | 18.377 ms | 25.751 ms | 0 % | 0 % | Cumple |

El guion `—` indica que esa estadística no fue incluida en el resumen
canónico correspondiente; no se la estima ni se la sustituye.

## Antes y después del pool

| Métrica | Sin pool | Con HikariCP (máx. 20) | Variación |
|---|---:|---:|---:|
| p95 | 11.182 ms | 8.507 ms | −23.92 % |
| p99 | 25.588 ms | 12.567 ms | −50.89 % |
| Throughput | 27,911.30 req/s | 36,698.65 req/s | +31.48 % |
| Fallos HTTP | 0 % | 0 % | Sin regresión |
| Fallos de negocio | 0 % | 0 % | Sin regresión |

El pool no hace que una operación individual sea “20 veces más rápida”. Evita
recrear conexiones JDBC en cada operación y permite reutilizar hasta 20
conexiones. El resultado observado fue menor latencia de cola y mayor
capacidad, sin afectar la validez de las respuestas.

## Métricas del servidor

Durante una corrida de carga sin pool se consultó Actuator. La métrica
`http.server.requests` registró 23,264,332 solicitudes, 24,722.56 segundos de
tiempo acumulado y un máximo de 81.77 ms para `POST /register`. Durante el
minuto 7 de stress, `jvm.threads.live` reportó 213 hilos vivos.

La exportación Prometheus de `http_server_requests_seconds` mostró los
cuantiles p50/p95/p99 como `0.0` s y solo el bucket `+Inf`. Por eso no se
interpreta ese `0.0` como una latencia de servidor real ni se fabrica una
comparación numérica cliente-servidor. La limitación está registrada como
[OBS-01](Gestion-de-defectos-y-mejoras#obs-01--percentiles-de-actuator-no-utilizables-para-comparar-p95-del-servidor).

Lo que sí se puede afirmar es que k6 mide la experiencia del cliente y que
Actuator confirmó que el servicio recibió las solicitudes; para un p95 de
servidor comparable se requiere calibrar el histograma y repetir una corrida
corta en un ambiente controlado.
