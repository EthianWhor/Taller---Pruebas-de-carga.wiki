# Resultados

> **Estado: pendiente de la corrida oficial.**
>
> Esta pagina se completa con las cifras de la bateria ejecutada en la maquina
> de entrega. No se publican numeros de ejemplo: un resultado inventado es peor
> que una tabla vacia, porque parece evidencia.
>
> ```bash
> node perf/tools/bateria.mjs
> node perf/tools/reporte.mjs
> ```
>
> Las tablas exactas quedan en `perf/results/RESULTADOS.md`, generadas a partir
> de los artefactos. Copielas aqui junto con las capturas de la corrida.
> Busque `«pendiente»` para encontrar lo que falta.

---

## Condiciones de la medicion

| Dato | Valor |
|---|---|
| Fecha | «pendiente» |
| CPU / nucleos | «pendiente» |
| Memoria | «pendiente» |
| Sistema operativo | «pendiente» |
| Version de k6 | «pendiente» |
| Escala aplicada | «pendiente» |

El generador de carga corre en la misma maquina que el servicio. Parte del
tiempo que mide k6 es k6 compitiendo por CPU con el servidor. Las cifras sirven
para ver la forma de las curvas y para comparar variantes entre si, no como
referencia de capacidad.

---

## Cumplimiento de SLO

| Escenario | p95 | p99 | Error HTTP | Negocio incorrecto | Throughput | Veredicto |
|---|---|---|---|---|---|---|
| `baseline` | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `load` | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `stress` | «pendiente» | «pendiente» | «pendiente» | — | «pendiente» | esperado: no cumple |
| `spike` | «pendiente» | «pendiente» | «pendiente» | — | «pendiente» | «pendiente» |
| `arrival` | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» |

---

## Comparacion contra la linea base

| Escenario | p95 | Variacion | Throughput | Variacion |
|---|---|---|---|---|
| `load` | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `stress` | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `spike` | «pendiente» | «pendiente» | «pendiente» | «pendiente» |

Lectura conjunta: si el p95 sube mucho mas de lo que sube el throughput, el
trabajo adicional no se esta convirtiendo en peticiones atendidas sino en cola.
Si el throughput se estanca mientras el p95 se dispara, ese estancamiento **es**
la capacidad maxima del sistema.

---

## Cliente contra servidor

| Escenario | p95 cliente (k6) | p95 servidor (Actuator) | Diferencia | Hilos Tomcat ocupados |
|---|---|---|---|---|
| `baseline` | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `load` | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `stress` | «pendiente» | «pendiente» | «pendiente» | «pendiente» |

La diferencia entre ambas columnas es tiempo de red mas tiempo **encolado**
antes de que un hilo tomara la peticion. Si el servidor responde en decimas de
milisegundo y el cliente mide cientos, el cuello de botella no esta en la logica
de negocio: hay mas peticiones en vuelo que capacidad para atenderlas.

| Lo que se observa | Lo que significa |
|---|---|
| Cliente y servidor parecidos | el trabajo real es el que tarda |
| Servidor bajo, cliente alto | la peticion espero turno |
| Ambos altos y subiendo con el tiempo | acumulacion de recursos |
| Cliente alto, servidor bajo, CPU al 100 % | el generador compite por CPU |

---

## Efecto del pool de conexiones

Variable independiente: `registry.pool.enabled`. Misma maquina, mismo binario,
mismo dataset, mismo escenario.

| Escenario | p95 sin pool | p95 con pool | Mejora | req/s sin pool | req/s con pool | Mejora |
|---|---|---|---|---|---|---|
| `baseline` | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `load` | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `stress` | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `spike` | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» | «pendiente» |

La mejora deberia ser pequena en `baseline` y grande en `load` y `stress`: con
20 usuarios apenas hay contencion, con 200 o 600 el mismo coste por peticion se
multiplica por la concurrencia. Si la mejora fuera uniforme en todos los
escenarios habria que sospechar de la medicion.

---

## Resultado de negocio bajo carga

| Escenario | Peticiones | Resultado correcto | Incorrecto | Descartadas |
|---|---|---|---|---|
| `baseline` | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `load` | «pendiente» | «pendiente» | «pendiente» | «pendiente» |
| `arrival` | «pendiente» | «pendiente» | «pendiente» | «pendiente» |

`/register` devuelve `200 OK` tanto cuando acepta el registro como cuando lo
rechaza. Esta tabla es la unica que distingue "el servicio responde" de "el
servicio responde bien".

`dropped_iterations` (columna "Descartadas") solo aparece en el modelo abierto y
es la senal de saturacion mas honesta de la bateria: peticiones que el sistema
no alcanzo siquiera a recibir.

---

## Capturas

> Incluya aqui las capturas de la salida de k6 al final de cada escenario y, si
> genero el panel HTML, sus graficas:
>
> ```bash
> K6_WEB_DASHBOARD=true K6_WEB_DASHBOARD_EXPORT=perf/results/reporte.html \
>   k6 run perf/scripts/register_person_k6.js --env SCENARIO=load
> ```
>
> k6 no genera reportes HTML de forma nativa por defecto, y `.jtl` es un formato
> de JMeter; para la entrega basta con el JSON del resumen.

«pendiente»

---

## Artefactos

| Artefacto | Ruta en el repositorio |
|---|---|
| Resumenes del cliente | `perf/results/resumen-*.json` |
| Volcados completos de k6 | `perf/results/summary-*.json` |
| Metricas del servidor | `perf/results/actuator-*.json` |
| Exposicion cruda de Prometheus | `perf/results/actuator-*.prom.txt` |
| Indice de la bateria | `perf/results/corridas.json` |
| Tablas generadas | `perf/results/RESULTADOS.md` |

Continua en [Conclusiones tecnicas](Conclusiones-tecnicas).
