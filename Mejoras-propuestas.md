# Mejoras propuestas

Ordenadas por relacion entre impacto y esfuerzo. Cada una indica que metrica
deberia moverse si funciona: una mejora de rendimiento sin una prediccion
falsable es una opinion.

---

## 1. Pool de conexiones — **aplicada**

**Problema.** Cada operacion de persistencia abria una conexion JDBC nueva, y
registrar un votante requiere dos operaciones: dos conexiones por peticion.

**Cambio.** HikariCP con `maximumPoolSize=20`, activo por defecto
(`registry.pool.enabled=true`). El modo anterior se conserva detras del mismo
interruptor para poder reproducir la medicion "antes".

**Metrica que debe moverse.** El p95 bajo `load` y `stress`; el p95 de
`baseline` casi no, porque con 20 usuarios apenas hay contencion.

**Resultado.** «pendiente»

---

## 2. Una sola operacion de base por peticion

**Problema.** `registerVoter` hace `existsById` y luego `save`: dos viajes a la
base por peticion, cuando la base ya sabe si el id existe —`id` es clave
primaria—.

**Cambio.** Intentar el `INSERT` directamente y capturar la violacion de clave
primaria para devolver `DUPLICATED`.

**Metrica que debe moverse.** Los viajes a la base por peticion caen a la mitad;
el efecto en el p95 deberia notarse mas cuanto mayor sea la latencia de la base.

**Efecto secundario que la hace mas atractiva.** Hoy hay una ventana entre la
comprobacion y la insercion: dos peticiones simultaneas con el mismo id pueden
pasar ambas la comprobacion. El cambio elimina esa condicion de carrera, porque
la unicidad la garantiza la base y no una lectura previa.

**Precaucion.** Es la unica propuesta que cambia la logica del servicio.
Requiere pruebas funcionales propias antes de adoptarla, y hay que tratar la
excepcion de clave duplicada sin convertirla en un `500`.

**Esfuerzo.** Medio.

---

## 3. Ajustar el tamano del pool con datos

**Problema.** `maximumPoolSize=20` es un punto de partida razonable, no un valor
medido.

**Como decidirlo.** Con dos metricas de Actuator durante `load`:

| Observacion | Diagnostico | Accion |
|---|---|---|
| `hikaricp_connections_pending_threads` > 0 de forma sostenida | el pool se queda corto | subir |
| `hikaricp_connections_active` nunca se acerca a 20 | el pool sobra | bajar |
| Ambas estables y el p95 alto | el cuello no es el pool | buscar en otro sitio |

**Advertencia.** Mas conexiones que trabajo concurrente real no mejora nada:
mueve la cola del pool a la base de datos, donde es mas cara y menos visible.

**Esfuerzo.** Bajo.

---

## 4. Revisar el maximo de hilos de Tomcat

**Cuando aplica.** Solo si `tomcat_threads_busy_threads` se pega al maximo
configurado durante `load` o `stress`. Si no llega, tocarlo no cambia nada.

**Precaucion.** Subir los hilos sin capacidad detras solo traslada la cola: las
peticiones dejan de esperar en la cola de conexiones y pasan a esperar dentro
del servicio, con peor visibilidad y mas memoria consumida.

**Esfuerzo.** Bajo.

---

## 5. Ejecutar el escenario de resistencia

**Problema.** `soak` (100 VUs durante 2 h) no formo parte de la corrida
obligatoria. Es el unico escenario que detecta fugas de memoria, conexiones sin
liberar y presion creciente de GC.

**Que vigilar.** La **tendencia**, no el valor: `jvm_memory_used_bytes{area="heap"}`
tras cada recoleccion completa, `jvm_gc_pause_seconds` y el p95 a lo largo del
tiempo. Un sistema puede pasar `load` y `stress` con holgura y caerse a las tres
horas de operacion normal.

**Esfuerzo.** Alto en tiempo de reloj, bajo en trabajo.

---

## 6. Separar generador de carga y servicio

**Problema.** k6 y el servicio comparten CPU. Parte del tiempo medido es k6
esperando procesador, lo que limita la validez de los valores absolutos.

**Cambio.** Ejecutar k6 en otra maquina, o fijar afinidad de nucleos: el
servicio en un conjunto, k6 en el resto. En la JVM hace falta ademas
`-XX:ActiveProcessorCount=N`, porque dimensiona sus hilos de GC al arrancar,
antes de que se le aplique la afinidad.

**Metrica que debe moverse.** La diferencia entre el p95 del cliente y el del
servidor deberia reducirse; si no se reduce, la cola era real y no un artefacto
del montaje. En los dos casos se aprende algo.

**Esfuerzo.** Medio.

---

## 7. Repetir cada escenario al menos dos veces

**Problema.** Con una sola repeticion no se puede distinguir una mejora real de
la variacion entre corridas identicas, que en una maquina de escritorio es
apreciable.

**Cambio.** Dos repeticiones por escenario, reportando ambas en lugar del
promedio. El promedio de dos corridas oculta precisamente lo que interesa saber:
cuanto varian.

**Regla practica.** Si la diferencia entre variantes es menor que la variacion
entre corridas identicas de la misma variante, no hay resultado que reportar.

**Esfuerzo.** Bajo (duplica el tiempo de la bateria).

---

## 8. Probar contra una base de datos real

**Problema.** H2 en memoria abre conexiones mucho mas baratas que un motor por
red. Las conclusiones sobre persistencia son conservadoras en magnitud.

**Cambio.** Repetir `baseline` y `load` contra PostgreSQL en contenedor, con y
sin pool.

**Prediccion falsable.** La diferencia entre las dos variantes deberia ser
**mayor** que con H2. Si fuera igual o menor, la explicacion del cuello de
botella estaria equivocada y habria que revisarla.

**Esfuerzo.** Medio.

---

## Resumen

| # | Mejora | Impacto esperado | Esfuerzo | Estado |
|---|---|---|---|---|
| 1 | Pool de conexiones | alto bajo carga | bajo | aplicada |
| 2 | Una operacion de base por peticion | medio-alto | medio | propuesta |
| 3 | Ajustar tamano del pool | bajo-medio | bajo | propuesta |
| 4 | Revisar hilos de Tomcat | condicional | bajo | propuesta |
| 5 | Ejecutar `soak` | informativo | alto en tiempo | pendiente |
| 6 | Separar generador y servicio | mejora la validez | medio | propuesta |
| 7 | Dos repeticiones por escenario | mejora la validez | bajo | propuesta |
| 8 | Base de datos real | confirma el diagnostico | medio | propuesta |

Las cuatro ultimas no mejoran el sistema: mejoran la **confianza en lo que se
mide**. En una primera iteracion de pruebas de rendimiento suelen valer mas que
las optimizaciones, porque sin ellas no se sabe si las optimizaciones funcionan.

Continua en [Reflexion final](Reflexion-final).
