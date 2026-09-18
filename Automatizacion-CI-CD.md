# Automatización CI/CD

El flujo ejecutable está en
[`.github/workflows/perf.yml`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_de_carga/blob/master/.github/workflows/perf.yml).

## Qué ocurre en cada Pull Request

1. GitHub descarga el código y configura JDK 17.
2. Maven empaqueta el servicio Spring Boot.
3. El runner inicia el JAR y espera activamente que
   `/actuator/health` responda.
4. Se instala k6.
5. En cada Pull Request se ejecutan baseline y load completos.
6. Se verifica tanto el camino de personas válidas como el resultado de negocio
   con votantes. Cada paso usa un rango de IDs distinto para que los registros
   creados por un escenario no se confundan con duplicados del siguiente.
7. Los escenarios stress, spike y soak se ejecutan manualmente desde
   `workflow_dispatch`.
8. Los `summary-*.json` se publican como artefacto, incluso cuando falle un
   gate.

## Gate de calidad

Baseline y load conservan los mismos *thresholds* de los escenarios de
laboratorio:

- p95 de HTTP 200 < 300 ms.
- p99 de HTTP 200 < 800 ms.
- Fallos HTTP < 1 %.
- Resultado de negocio incorrecto < 1 %.

Si alguno se incumple, k6 devuelve un código de salida distinto de cero y el
workflow falla. Load tarda aproximadamente 14 minutos, por lo que cada Pull
Request consume más tiempo de GitHub Actions, pero cumple de forma literal el
requisito de la asignación. Stress, spike y soak quedan como ejecución manual.
