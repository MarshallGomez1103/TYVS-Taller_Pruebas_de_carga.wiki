# Ejecución y evidencia

## Preparación verificada

Antes de las corridas se verificó que el proyecto compilara y que el servicio
respondiera correctamente:

```bash
cd registraduria
mvn clean verify
mvn -DskipTests spring-boot:run
```

En otra terminal, desde la raíz del repositorio:

```bash
curl http://localhost:8080/actuator/health
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana","id":999003,"age":30,"gender":"FEMALE","alive":true}'
```

La verificación devolvió `UP` y el registro válido devolvió `VALID`. La
compilación ejecutó cuatro pruebas de integración sin fallos.

> La base H2 conserva estado mientras el proceso siga vivo. Por ello el
> servicio se reinició entre corridas que debían reutilizar el rango de IDs.

## Comandos de escenarios

Los comandos se ejecutan desde la raíz del repositorio. El servicio debe estar
activo en `http://localhost:8080`.

```bash
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=baseline \
  perf/scripts/register_person_k6.js

k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=baseline \
  perf/scripts/register_voter_k6.js

k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=load \
  perf/scripts/register_person_k6.js

k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=stress \
  perf/scripts/register_person_k6.js
```

Las corridas se guardan mediante `handleSummary()`. Para que el p99 esté
presente en los resúmenes, se usa:

```bash
--summary-trend-stats="avg,min,med,max,p(90),p(95),p(99)"
```

## Artefactos canónicos

Solo se versionaron los cinco JSON que sustentan la entrega. Cada archivo es un
resumen compacto de k6, no un volcado masivo de muestras.

| Archivo | Uso |
|---|---|
| `summary-baseline-personas.json` | Línea base de personas |
| `summary-voters-baseline.json` | Línea base de validación de negocio |
| `summary-load-50us.json` | Load antes del pool |
| `summary-load-pool.json` | Load después del pool |
| `summary-stress-pool.json` | Stress después del pool |

Puede consultarlos en el
[repositorio](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_de_carga/tree/master/perf/results).

## Verificación corta de las seis reglas

Se ejecutó una instancia limpia en el puerto 8081 con el escenario `ci` (20
VUs, 60 segundos) usando `register_voter_k6.js`. La corrida produjo 11,839
solicitudes HTTP, p95 de 1.383 ms, p99 de 4.239 ms, 0 % de fallos HTTP y 0 % de
resultados de negocio incorrectos. El resumen está en
`summary-voters-ci.json`.
