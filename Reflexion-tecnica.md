# Reflexión técnica

Las mediciones confirman por qué un promedio no basta para hablar de
rendimiento. El p95 indica el límite que no supera el 95 % de las respuestas;
el p99 mira una cola todavía más exigente. Por esa razón p99 siempre es igual o
mayor que p95, y valores menores son mejores.

El hallazgo principal estuvo en la forma de administrar las conexiones JDBC. Al
usar un pool reutilizable de 20 conexiones, el p95 bajó 23.92 %, el p99 bajó
50.89 % y el throughput aumentó 31.48 %, sin introducir fallos HTTP ni
resultados de negocio incorrectos. Esto muestra una mejora de eficiencia, no
una garantía de que el sistema sea 20 veces más rápido ni una estimación de
capacidad de producción.

La métrica más valiosa para vigilar la experiencia de los usuarios fue la
latencia de cola (p95 y p99), acompañada de throughput y tasas de error. El
stress con 600 VUs se mantuvo dentro de los SLO del taller, pero esa conclusión
está limitada al ambiente local: H2 vive en memoria y el inyector y el servidor
comparten computador.

También quedó una mejora pendiente de observabilidad. Actuator permitió
confirmar solicitudes y observar 213 hilos vivos durante stress, pero sus
percentiles Prometheus no tuvieron resolución útil. Antes de atribuir una
degradación futura a red, cola o código de negocio, se debe calibrar el
histograma del servidor y volver a contrastar la métrica de cliente con la del
servidor.
