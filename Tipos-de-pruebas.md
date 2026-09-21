# Tipos de pruebas de rendimiento

Todas miden lo mismo —latencia, throughput, errores, recursos— pero buscan
defectos distintos. Elegir mal el tipo es la forma mas rapida de terminar con
una medicion impecable que no responde la pregunta que se tenia.

---

## Resumen

| Tipo | Forma de la carga | Duracion | Que defecto busca |
|---|---|---|---|
| Smoke de performance | baja, constante | 1–2 min | que el montaje funciona |
| Baseline | moderada, constante | 5 min | establecer la referencia |
| Carga | rampa hasta la demanda esperada | 10–20 min | ¿cumple el SLO en operacion normal? |
| Estres | rampa mas alla de la capacidad | 10–15 min | ¿donde se rompe y como? |
| Pico (spike) | salto brusco y vuelta | 4–5 min | ¿se recupera? |
| Resistencia (soak) | constante, prolongada | 1–4 h | fugas y degradacion lenta |
| Regresion | igual que baseline | 5 min | ¿empeoro respecto del build anterior? |

---

## Smoke de performance

Carga baja durante uno o dos minutos. No mide capacidad: comprueba que el
servicio responde, que el dataset se lee, que las rutas son correctas y que las
metricas llegan.

Es barato y evita el error mas caro de este campo: descubrir a los 14 minutos de
un escenario de carga que el CSV estaba mal, que el servicio no arranco o que
las respuestas eran todas `DUPLICATED`.

---

## Baseline

Carga moderada y constante —en este taller, 20 usuarios virtuales durante 5
minutos— con el sistema en estado conocido.

No es un examen: es la **referencia** contra la que se comparan las demas
corridas. Un "el p95 empeoro un 40 %" sin linea base no significa nada.

Si el SLO ya se incumple aqui, el problema no es de capacidad sino de diseno:
con 20 usuarios no hay cola que justifique una latencia alta, asi que el tiempo
se va en el trabajo real y hay que buscarlo en el codigo.

---

## Prueba de carga

Rampa hasta la demanda esperada, se sostiene, y se baja. En este taller: 0 → 200
VUs en 2 minutos, 10 minutos sostenidos, 2 minutos de bajada.

Es el escenario que decide si el sistema sirve. Las tres fases importan:

- **La subida** muestra como se degrada la latencia al aumentar la concurrencia.
  Un salto abrupto en un punto concreto suele marcar el agotamiento de un
  recurso.
- **El sostenimiento** es donde se leen los percentiles del informe: es el unico
  tramo con condiciones estables.
- **La bajada** muestra si el sistema se recupera o si algo quedo acumulado.

---

## Prueba de estres

Se empuja mas alla de la capacidad hasta encontrar el punto de fallo. Aqui: 200
→ 600 VUs.

**Esta disenada para incumplir el SLO.** Su valor no esta en pasar sino en
responder dos preguntas concretas:

1. ¿En cuantos usuarios el p95 cruza el objetivo?
2. ¿En cuantos el throughput deja de crecer?

La segunda es la mas importante: ese estancamiento **es** la capacidad real del
sistema. A partir de ahi, mas carga solo produce mas cola.

Tambien importa **como** se rompe. Degradarse gradualmente es aceptable;
devolver errores en cascada o quedarse sin responder no lo es.

Por eso este escenario no bloquea el pipeline: un control que se pone rojo por
motivos esperados entrena al equipo a ignorar el rojo.

---

## Prueba de pico (spike)

Salto brusco —de 50 a 300 VUs en un minuto— y vuelta.

Lo que se evalua no es el pico sino la **recuperacion**. Un sistema puede
degradarse durante el pico y seguir siendo correcto si vuelve a su latencia
normal poco despues. Si no vuelve, algo se acumulo y no se libero: conexiones,
hilos, memoria, entradas en una cola.

Modela eventos reales: una campana, una noticia, el ultimo dia de un plazo.

---

## Prueba de resistencia (soak)

Carga constante durante horas. Aqui: 100 VUs durante 2 horas.

Es el unico escenario que encuentra defectos que **dependen del tiempo**, no de
la intensidad:

- fugas de memoria que tardan en manifestarse;
- conexiones o descriptores de archivo que no se liberan;
- presion creciente sobre el recolector de basura;
- crecimiento de tablas o caches sin limite.

Un sistema puede pasar `load` y `stress` con holgura y caerse a las tres horas
de operacion normal. La metrica a vigilar no es el valor de la latencia sino su
**tendencia**: si sube de forma monotona con carga constante, hay acumulacion.

---

## Prueba de regresion

Repeticion exacta del baseline sobre un build nuevo, para comparar. Es el tipo
que da sentido a versionar los resultados: sin el historico, no hay con que
comparar.

---

## Como encajan

El orden natural no es aleatorio:

1. **Smoke** para validar el montaje.
2. **Baseline** para tener referencia.
3. **Carga** para saber si sirve.
4. **Estres** para saber donde esta el limite.
5. **Pico** para saber si aguanta lo imprevisto.
6. **Soak** para saber si aguanta el tiempo.
7. **Regresion** en cada cambio, para no perder lo ganado.

Saltarse el baseline y empezar por la carga es el error mas comun: se obtiene un
numero sin nada con que compararlo.
