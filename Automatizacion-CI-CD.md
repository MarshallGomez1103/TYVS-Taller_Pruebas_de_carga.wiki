# Automatización CI/CD

El flujo ejecutable está en
[`.github/workflows/perf.yml`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_de_carga/blob/master/.github/workflows/perf.yml).

## Qué ocurre en cada Pull Request

1. GitHub descarga el código y configura JDK 17.
2. Maven empaqueta el servicio Spring Boot.
3. El runner inicia el JAR y espera activamente que
   `/actuator/health` responda.
4. Se instala k6.
5. Se ejecuta el escenario `ci`: 20 VUs durante 60 segundos.
6. Se verifica tanto el camino de personas válidas como el resultado de negocio
   con votantes. Este segundo gate usa un rango de IDs distinto para que los
   registros creados por el primer gate no se confundan con duplicados.
7. Los `summary-*.json` se publican como artefacto, incluso cuando falle un
   gate.

## Gate de calidad

El escenario `ci` conserva los mismos *thresholds* de los escenarios de
laboratorio:

- p95 de HTTP 200 < 300 ms.
- p99 de HTTP 200 < 800 ms.
- Fallos HTTP < 1 %.
- Resultado de negocio incorrecto < 1 %.

Si alguno se incumple, k6 devuelve un código de salida distinto de cero y el
workflow falla. El escenario `ci` existe únicamente para automatización:
baseline, load y stress mantienen sus duraciones académicas originales.

Las ejecuciones extensas (load, stress, spike o soak) no corren en cada PR para
evitar una revisión lenta y una carga innecesaria. Se reservan para una
ejecución manual o nocturna.
