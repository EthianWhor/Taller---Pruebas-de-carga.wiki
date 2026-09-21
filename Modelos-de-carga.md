# Modelos de carga

La decision mas consecuente del diseno de una prueba de rendimiento no es
cuantos usuarios poner, sino **que se fija y que se deja variar**.

---

## Los dos modelos

| | Modelo cerrado | Modelo abierto |
|---|---|---|
| Se fija | usuarios simultaneos (VUs) | peticiones por segundo |
| Resulta | el throughput | la concurrencia |
| Ejecutores de k6 | `constant-vus`, `ramping-vus` | `constant-arrival-rate` |
| Modela | usuarios con sesion que esperan respuesta | trafico entrante independiente del sistema |

---

## Por que la diferencia importa

En el **modelo cerrado** cada usuario virtual envia una peticion, espera la
respuesta, y envia la siguiente. Si el sistema se degrada, cada usuario tarda
mas en completar su ciclo y por tanto envia **menos** peticiones por minuto.

La consecuencia es contraintuitiva y es la razon por la que este modelo puede
enganar: **la carga se reduce sola justo cuando deberia aumentar**. El sistema
se hunde, pero como recibe menos trabajo, parece estabilizarse. El throughput se
aplana y la latencia sube de forma suave, cuando en realidad hay una cola
creciendo.

En el **modelo abierto** la tasa de llegada no cede. Las peticiones entran a 100
por segundo, atienda el sistema o no. Si no da abasto, la cola crece; y cuando
k6 no puede ni lanzar la iteracion a tiempo, la descarta y la cuenta en
`dropped_iterations`.

**`dropped_iterations` es la senal de saturacion mas honesta de esta bateria.**
No hay forma de interpretarla de otro modo: hubo trabajo que el sistema no
alcanzo a recibir.

---

## Cual corresponde a que

| Situacion real | Modelo |
|---|---|
| Usuarios navegando una aplicacion | cerrado |
| Operadores usando un sistema interno | cerrado |
| API publica que recibe trafico de terceros | abierto |
| Cola de mensajes, eventos, webhooks | abierto |
| SLO redactado como "N peticiones por segundo" | abierto |
| SLO redactado como "N usuarios concurrentes" | cerrado |

La regla practica: si el numero de peticiones que entran **depende** de lo
rapido que responda el sistema, el modelo es cerrado. Si entran igual pase lo
que pase, es abierto.

---

## Que hace este taller

Usa **los dos**, a proposito, porque cada uno oculta algo distinto y verlos
juntos es lo que da la imagen completa.

| Escenario | Modelo | Configuracion |
|---|---|---|
| `baseline` | cerrado | 20 VUs constantes, 5 min |
| `load` | cerrado | rampa 0 → 200 → 0 VUs, 14 min |
| `stress` | cerrado | rampa 200 → 600 VUs, 10 min |
| `spike` | cerrado | 50 → 300 → 50 VUs, 4 min |
| `soak` | cerrado | 100 VUs constantes, 2 h |
| `arrival` | **abierto** | 100 req/s, 5 min |

El escenario `arrival` existe para poder poner su resultado al lado del de
`baseline` y ver la diferencia con los mismos ojos.

---

## Rampas: por que no se empieza de golpe

Ninguno de los escenarios arranca en su carga objetivo. Hay tres razones y
ninguna es estetica:

1. **La JVM necesita calentarse.** Las primeras peticiones se ejecutan
   interpretadas, antes de que el compilador JIT actue. Arrancar en 200 VUs
   mezcla el coste del arranque con el de la operacion.
2. **Una rampa muestra el punto de quiebre.** Si se salta directamente al
   objetivo, se obtiene un unico numero: cumple o no cumple. Con rampa se ve
   **donde** empieza a degradarse, que es la informacion util.
3. **Un salto instantaneo mide otra cosa.** Mide la reaccion a un pico, que es
   justo lo que hace el escenario `spike`. Confundir los dos lleva a reportar un
   problema de elasticidad como si fuera de capacidad.

---

## Escalar sin deformar

Los escenarios de este repositorio se pueden ejecutar mas cortos o con menos
usuarios sin cambiar su forma:

```bash
k6 run perf/scripts/register_person_k6.js \
  --env SCENARIO=load --env DUR_SCALE=0.1 --env VU_SCALE=0.25
```

`DUR_SCALE` multiplica todas las duraciones (con un minimo de 10 s por tramo) y
`VU_SCALE` todos los usuarios. Una rampa sigue siendo una rampa y un pico sigue
subiendo seis veces.

**No se puede usar `--vus` ni `--duration` por linea de comandos.** Cuando un
script define `options.scenarios`, k6 rechaza los atajos de CLI con el error
`using multiple execution config shortcuts and scenarios simultaneously is not
supported`. Por eso el escalado se aplica dentro del script, sobre la definicion
del escenario.

**Una corrida escalada no es la corrida oficial.** Sirve para validar el montaje
y para detectar regresiones en un pull request, pero los percentiles de una
rampa de 12 segundos no son comparables con los de una de 2 minutos: la JVM no
alcanza a estabilizarse. Cada resumen registra con que escala se tomo.

---

## Usuarios virtuales no son usuarios

Un VU de k6 envia peticiones tan rapido como puede, sin pausas de lectura. Veinte
VUs no equivalen a veinte personas usando la aplicacion: equivalen a una
concurrencia mucho mayor.

La variable `SLEEP_MS` introduce una pausa por iteracion para acercarse al
comportamiento real. El script de rendimiento no la usa (mide el techo del
servicio); el de resultado de negocio usa 100 ms, porque su objetivo no es
saturar sino comprobar correccion bajo carga sostenida.

Al comunicar resultados, "el sistema aguanta 200 VUs" y "el sistema aguanta 200
usuarios" no son la misma afirmacion. La primera es la que se midio.
