# Taller de Pruebas de Carga y Rendimiento

Esta Wiki documenta el plan, ejecución y evidencia del servicio de
Registraduría, cuyo endpoint crítico es `POST /register`. Las pruebas se
ejecutaron localmente con k6 contra Spring Boot y H2 en memoria.

## Objetivo

Medir la capacidad del endpoint, comprobar sus SLO y encontrar oportunidades
de mejora sin sacrificar la respuesta de negocio. Se incluyeron tres escenarios
obligatorios: baseline, carga y estrés; además, una prueba independiente valida
que un `200 OK` tenga el resultado de negocio esperado.

## Navegación

- [Plan de pruebas](Plan-de-pruebas)
- [Ejecución y evidencia](Ejecucion-y-evidencia)
- [Resultados y observabilidad](Resultados-y-observabilidad)
- [Gestión de defectos y mejoras](Gestion-de-defectos-y-mejoras)
- [Automatización CI/CD](Automatizacion-CI-CD)
- [Reflexión técnica](Reflexion-tecnica)

## Resumen ejecutivo de evidencia

| Escenario | VUs / forma | p95 | Errores HTTP | Resultado de negocio incorrecto |
|---|---:|---:|---:|---:|
| Baseline personas | 20 VUs, 5 min | 1.512 ms | 0 % | 0 % |
| Baseline votantes | 20 VUs, 5 min | 1.057 ms | 0 % | 0 % |
| CI votantes | 20 VUs, 60 s | 1.383 ms | 0 % | 0 % |
| Load con pool | 0→200 VUs, 14 min | 8.507 ms | 0 % | 0 % |
| Stress con pool | 200→600 VUs, 10 min | 18.377 ms | 0 % | 0 % |

Los resultados completos se conservan en
[`perf/results/`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_de_carga/tree/master/perf/results),
y el código y los scripts son reproducibles desde el repositorio.
