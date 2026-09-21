# Ejecucion

Como se levantan las pruebas, que comandos se usan, que produce cada corrida y
como funciona el pipeline.

---

## Requisitos

| Herramienta | Version | Para que |
|---|---|---|
| JDK | 17+ | compilar y ejecutar el servicio |
| Maven | 3.8+ | construir el jar |
| k6 | 0.45+ | ejecutar los escenarios |
| Node.js | 18+ | bateria, Actuator e informe (opcional) |

Node solo hace falta para la automatizacion. Todos los escenarios se pueden
ejecutar con `k6 run` a mano.

---

## Levantar el servicio

```bash
cd registraduria
mvn -DskipTests clean package
java -jar target/registraduria-1.0-SNAPSHOT.jar
```

Comprobar:

```bash
curl http://localhost:8080/actuator/health
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Ana\",\"id\":999001,\"age\":30,\"gender\":\"FEMALE\",\"alive\":true}"
# VALID
```

Repetir el mismo `curl` con el mismo id devuelve `DUPLICATED`. Es correcto: la
regla de unicidad funciona. Use otro id.

**Dos rutas distintas.** Los comandos de Maven van dentro de `registraduria/`
(ahi esta el `pom.xml`); los de k6 van desde la **raiz del repositorio**, porque
las rutas `perf/...` son relativas a ella. Es el error mas comun de este taller.

---

## Corrida oficial

```bash
node perf/tools/bateria.mjs
node perf/tools/reporte.mjs
```

La bateria ejecuta los cuatro escenarios contra las dos variantes del servicio
(sin pool y con pool). Por cada uno:

1. reinicia el servicio con la variante correspondiente,
2. espera a que `/actuator/health` responda `UP`,
3. lo calienta con 400 peticiones,
4. captura las metricas del servidor antes de empezar,
5. ejecuta k6 **muestreando Actuator cada dos segundos** y quedandose con el
   maximo de cada metrica,
6. **vuelve a capturar el servidor antes de apagar** —al morir el proceso las
   metricas se van con el—,
7. apaga y pasa al siguiente.

El muestreo del paso 5 no es un adorno. Cuando k6 termina, los hilos de Tomcat
vuelven a 1, la cola del pool se vacia y la CPU baja: una lectura tomada solo al
final describe un sistema en reposo, no el que se estaba midiendo. El pico de
saturacion —que es justo lo que hay que reportar— dura lo que dura la carga.

Son alrededor de 2 horas. El informe se genera despues a partir de los
artefactos.

Ensayo previo, para validar el montaje sin gastar las dos horas:

```bash
node perf/tools/bateria.mjs --dur-scale 0.1 --vu-scale 0.25
```

| Opcion | Por defecto | Para que |
|---|---|---|
| `--escenarios` | `baseline,load,stress,spike` | que escenarios correr |
| `--variantes` | `nopool,pool` | con y sin pool de conexiones |
| `--dur-scale` | `1` | factor de duracion |
| `--vu-scale` | `1` | factor de usuarios virtuales |
| `--calentamiento` | `400` | peticiones previas |
| `--no-build` | — | omitir `mvn package` |

---

## Escenarios sueltos

```bash
# Rendimiento sobre el camino feliz
k6 run perf/scripts/register_person_k6.js \
  --env BASE_URL=http://localhost:8080 --env SCENARIO=baseline

# Resultado de negocio bajo carga
k6 run perf/scripts/register_voter_k6.js \
  --env BASE_URL=http://localhost:8080 --env SCENARIO=load

# Modelo abierto: 100 peticiones por segundo
k6 run perf/scripts/register_voter_k6.js \
  --env BASE_URL=http://localhost:8080 --env SCENARIO=arrival
```

**Reinicie el servicio entre corridas**, o desplace el rango de ids con
`--env ID_BASE=1000000000`. Si no, todo lo que esperaba `VALID` devuelve
`DUPLICATED` y parece un fallo masivo del servicio.

**No use `set VAR=...` en Windows.** En `cmd`, `set BASE_URL="http://..."` guarda
las comillas dentro del valor y la URL resulta invalida; ademas, un comando que
empiece por `set` no ejecuta k6, solo define una variable. La forma portable
—igual en Windows, macOS y Linux— es `--env`.

**No use `--vus` ni `--duration`.** Los scripts definen `options.scenarios` y k6
rechaza la combinacion con `using multiple execution config shortcuts and
scenarios simultaneously is not supported`. Para acortar una corrida:
`--env DUR_SCALE=0.2`.

---

## Que produce cada corrida

| Archivo | Contenido |
|---|---|
| `resumen-[variante-]<escenario>.json` | las cifras del informe |
| `summary-[variante-]<escenario>.json` | el volcado completo de k6 |
| `actuator-<variante>-<escenario>.json` | metricas del servidor |
| `actuator-<variante>-<escenario>.prom.txt` | exposicion cruda de Prometheus |
| `corridas.json` | indice con maquina, fecha, escala y codigos de salida |
| `RESULTADOS.md` | las tablas, **generadas** |

`RESULTADOS.md` no se edita a mano: se regenera en cada corrida. Copiar
percentiles de una terminal a un Markdown es donde se cuelan los errores que
nadie detecta despues.

**Cuidado con `-o json=`.** Esa opcion vuelca cada punto de dato individual, no
un resumen: una corrida de 10 segundos con 5 VUs genera un archivo de mas de 200
MB. Para el analisis normal basta el resumen de `handleSummary`.

---

## Metricas del servidor

```bash
node perf/tools/actuator.mjs --url http://localhost:8080
```

O sin Node:

```bash
curl -s http://localhost:8080/actuator/prometheus | grep 'http_server_requests_seconds{'
curl -s http://localhost:8080/actuator/prometheus | grep tomcat_threads
curl -s http://localhost:8080/actuator/prometheus | grep hikaricp
```

Se lee `/actuator/prometheus` y no `/actuator/metrics` porque el segundo solo
devuelve `COUNT`, `TOTAL_TIME` y `MAX`: los percentiles solo aparecen en el
formato Prometheus.

---

## Integracion continua

`.github/workflows/perf.yml` define tres trabajos:

| Job | Cuando | Bloquea |
|---|---|---|
| `pruebas` | push y pull request | si |
| `rendimiento` | push y pull request | si |
| `escenario-largo` | manual | no |

**El workflow levanta el servicio el mismo.** Es el error mas comun al llevar
pruebas de carga a CI: se configura k6 impecablemente y se apunta a un servicio
que nadie arranco. Ademas espera al `/actuator/health` en un bucle en lugar de
dormir treinta segundos fijos, que es la fuente clasica de pipelines que fallan
una de cada cinco veces.

**En un pull request solo corre el escenario corto.** `load` dura 14 minutos y
bloquearia la revision. Los largos van en `workflow_dispatch`.

**El gate no necesita logica adicional.** Los `thresholds` de los scripts ya son
el criterio: si el p95 supera el SLO o la tasa de error pasa del 1 %, k6 termina
con codigo 99 y el paso falla solo.

**El escenario de estres no bloquea**, porque esta disenado para incumplir el
SLO. Un control que se pone rojo por motivos esperados entrena al equipo a
ignorar el rojo.

Los artefactos de cada ejecucion (resumenes y metricas del servidor, nunca los
volcados completos) quedan publicados en la pestana de la ejecucion.

---

## Errores que cuestan una tarde

| Sintoma | Causa | Solucion |
|---|---|---|
| `using multiple execution config shortcuts...` | `--vus` o `--duration` con `options.scenarios` | `--env DUR_SCALE` |
| Fallo del 100 % en la segunda corrida | los ids ya existen | reiniciar, o `--env ID_BASE` |
| Archivo de resultados de 200 MB | `-o json=` | usar el resumen |
| Se pierde el resumen de una variante | mismo nombre de archivo | `--env VARIANTE=` |
| El p95 del servidor es siempre igual | histograma con minimo de 1 ms | `minimum-expected-value=50us` |
| No hay metricas de Tomcat | Boot 2.7 no las publica | `server.tomcat.mbeanregistry.enabled=true` |
| `/actuator/prometheus` da 404 | falta el registro de Micrometer | anadir `micrometer-registry-prometheus` |
