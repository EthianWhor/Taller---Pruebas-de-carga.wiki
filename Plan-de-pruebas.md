# Plan de pruebas

Version completa en el repositorio: `PLAN-DE-PRUEBAS.md`. Esta pagina resume lo
que hay que saber para entender los resultados.

---

## Objetivo

Determinar si `POST /register` sostiene la demanda esperada dentro de los
objetivos acordados, localizar el punto en que deja de hacerlo e identificar la
causa raiz con evidencia del cliente **y** del servidor.

Tres preguntas concretas que el plan debe poder responder al terminar:

1. ¿Cuanta carga aguanta cumpliendo el SLO?
2. ¿Que se rompe primero cuando deja de aguantar?
3. ¿Que cambio concreto mueve ese limite, y cuanto lo mueve?

---

## Alcance

**Dentro:** `POST /register`, las seis clases de resultado del dominio, la capa
de persistencia tal como la usa el servicio, y las metricas del servidor.

**Fuera:** seguridad y autenticacion (el endpoint no tiene control de acceso en
esta version), rendimiento contra una base de datos remota, y escalado
horizontal (hay una sola instancia).

---

## Objetivos de servicio

| Indicador | Objetivo | Como se mide |
|---|---|---|
| Latencia p95 | <= 300 ms | `http_req_duration{status:200}` |
| Latencia p99 | <= 800 ms | `http_req_duration{status:200}` |
| Tasa de error HTTP | < 1 % | `http_req_failed` |
| Resultado de negocio incorrecto | < 1 % | `register_failed` |
| Throughput | >= 100 req/s | `http_reqs` |

**El cuarto indicador es el que distingue este plan de uno generico.**
`/register` devuelve `200 OK` tanto cuando acepta como cuando rechaza: la
respuesta de negocio va en el cuerpo. Sin este indicador, un servicio que
rechazara el 100 % de los registros pasaria la prueba con 0 % de error.

Se mide comparando la respuesta de cada peticion contra la columna `expected`
del dataset, fila por fila.

---

## Escenarios

| Escenario | Modelo | Forma | Duracion | Pregunta que responde |
|---|---|---|---|---|
| `baseline` | cerrado | 20 VUs | 5 min | ¿cual es la referencia estable? |
| `load` | cerrado | 0→200→0 VUs | 14 min | ¿aguanta la demanda esperada? |
| `stress` | cerrado | 200→600 VUs | 10 min | ¿donde esta el limite? |
| `spike` | cerrado | 50→300→50 VUs | 4 min | ¿se recupera tras un pico? |
| `soak` | cerrado | 100 VUs | 2 h | ¿se degrada con el tiempo? |
| `arrival` | abierto | 100 req/s | 5 min | ¿cumple el SLO en throughput? |
| `regression` | cerrado | 20 VUs | 5 min | ¿empeoro respecto del build anterior? |

---

## Datos de prueba

| Dataset | Filas | Para que |
|---|---|---|
| `persons.csv` | 500 | rendimiento sobre el camino feliz |
| `voters.csv` | 512 | correccion del resultado de negocio |

`voters.csv` cubre las clases de equivalencia del dominio:

| `expected` | Filas |
|---|---|
| `VALID` | 333 |
| `UNDERAGE` | 99 (incluye la fila de edad 0) |
| `DEAD` | 70 |
| `INVALID_AGE` | 10 |

Las filas de **edad 120** (espera `VALID`) y **edad 121** (espera
`INVALID_AGE`) son el borde exacto entre las dos clases que mas se confunden.
Bajo carga verifican que la regla no se degrada.

**Ningun id se repite.** Cada iteracion construye el suyo como
`ID_BASE + (__VU * 1.000.000) + (__ITER % 1.000.000)`. Sin esto, la regla de
unicidad convertiria toda la prueba en una medicion de `DUPLICATED`. Con 600 VUs
el maximo es 601.000.000, holgadamente dentro del `int` de Java.

`persons.csv` se genera con semilla fija: un dataset aleatorio que cambia en cada
ejecucion arruinaria la comparacion entre corridas.

---

## Ambiente

| Elemento | Valor |
|---|---|
| Servicio | Spring Boot 2.7.18, JDK 17, Tomcat embebido |
| Persistencia | H2 en memoria |
| Pool de conexiones | HikariCP, 20 conexiones (conmutable) |
| Generador de carga | k6, en la **misma maquina** |
| Observabilidad | Actuator + Micrometer, formato Prometheus |

**Limitacion declarada antes de mostrar cifras:** el generador de carga y el
servicio comparten CPU. Parte del tiempo que mide k6 es k6 compitiendo por
procesador. Las cifras sirven para ver la forma de las curvas y para comparar
variantes entre si; no son una referencia de capacidad en produccion.

---

## Control del estado de prueba

Dos decisiones que no son opcionales:

**Calentamiento.** 400 peticiones antes de cada escenario. Las primeras
peticiones contra una JVM fria se ejecutan interpretadas; medir sin calentar
infla el p99 de las corridas cortas y hace que dos corridas identicas no se
parezcan.

**Reinicio entre escenarios.** La base H2 vive mientras viva el proceso. Sin
reiniciar, la segunda corrida reutiliza ids y el servicio responde `DUPLICATED`
donde se esperaba `VALID`: la tasa de fallo se dispara y parece un problema
grave del sistema cuando solo es estado que sobrevivio.

La gestion del estado de prueba es parte del diseno, no un detalle de
implementacion, y es de las primeras cosas que se rompen al llevar estas pruebas
a un entorno compartido.

---

## Riesgos

| Riesgo | Mitigacion |
|---|---|
| Generador y servicio compiten por CPU | declararlo; comparar variantes, no valores absolutos |
| Estado acumulado en H2 | reinicio por escenario; `ID_BASE` como alternativa |
| Desbordamiento del rango de ids | cota calculada: 601.000.000 con 600 VUs |
| Corrida escalada usada como oficial | la escala se registra en cada resumen |
| JIT sin calentar | 400 peticiones de calentamiento |
| Histograma del servidor sin resolucion | `minimum-expected-value=50us` |
| `stress` marca el pipeline en rojo | `stress` no bloquea; solo `baseline` es gate |
| Volcados de cientos de MB | solo se versionan los resumenes |

---

## Criterios de entrada y salida

**Para empezar a medir:** `mvn verify` en verde, `/actuator/health` respondiendo
`UP`, puerto 8080 libre, nada mas compitiendo por CPU.

Si el contrato del endpoint no se cumple con una sola peticion, no tiene sentido
lanzarle cien por segundo: un escenario de carga contra un endpoint roto solo
mide lo rapido que devuelve errores.

**Para dar la medicion por valida:** la corrida termino sin errores de ejecucion,
existen los tres artefactos (resumen de cliente, volcado completo, metricas de
servidor), la escala quedo registrada, y el porcentaje de resultados de negocio
incorrectos se explica en lugar de ignorarse.
