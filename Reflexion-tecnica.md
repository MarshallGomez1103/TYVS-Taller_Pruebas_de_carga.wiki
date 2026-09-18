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

La observabilidad también dejó una lección concreta. Tras calibrar el
histograma desde 1 µs, el p95 del cliente fue 1.383 ms y el del servidor 0.425
ms. Esta diferencia de 0.958 ms representa el recorrido y la espera anteriores
al procesamiento. Así, ante una degradación futura se podrá separar mejor la
cola y el transporte del tiempo de negocio; en la carga alta ya se identificó
la creación repetida de conexiones como el cuello mitigado por HikariCP.
