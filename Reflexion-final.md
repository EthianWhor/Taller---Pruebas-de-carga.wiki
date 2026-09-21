# Reflexion final

Las tres preguntas que cierra el taller, con las respuestas fundamentadas en lo
que se midio.

> Complete los `«pendiente»` con sus cifras antes de entregar. Las
> orientaciones indican que suele ocurrir y por que; si su medicion muestra otra
> cosa, la respuesta correcta es explicar por que, no ajustarla a lo esperado.

---

## ¿Que metrica fue la mas sensible y por que?

«pendiente»

**Orientacion.** La candidata natural es el **p95 del cliente**, porque acumula
el tiempo de cola, y la cola crece de forma no lineal con la concurrencia.

Lo que suele verse al comparar `baseline` con `load`:

| Metrica | Comportamiento tipico | Por que |
|---|---|---|
| p50 | casi plano | la mitad de las peticiones encuentra un hilo libre |
| p95 | se dispara | recoge las que esperaron |
| Media | sube poco | la arrastran las rapidas |
| Throughput | se aplana | ya no hay capacidad que aprovechar |

Ahi esta el argumento contra reportar promedios: **la media y la mediana ocultan
exactamente el problema que se esta buscando**. Un servicio con media de 40 ms y
p95 de 900 ms funciona mal para una peticion de cada veinte, y el promedio no lo
dice.

Segunda candidata, dependiendo del escenario: `dropped_iterations` en el modelo
abierto. No es sensible —es binaria—, pero cuando se activa no admite
interpretacion optimista.

---

## ¿Cual fue el principal cuello de botella y como se mitigo?

«pendiente»

**Lo encontrado.** La adquisicion de conexiones JDBC:
`RegistryRepository.getConnection()` abria una conexion nueva en cada operacion,
y registrar un votante requiere dos. Dos conexiones creadas y destruidas por
peticion.

**Como se localizo.** No con k6. k6 dijo que el p95 subia; eso es un sintoma
compatible con media docena de causas distintas. Lo que lo localizo fue poner
tres cosas al lado:

1. el p95 del **servidor** se mantenia bajo → el tiempo no se iba atendiendo;
2. los hilos de Tomcat estaban ocupados → se iba **esperando**;
3. el codigo abria una conexion por operacion, y eso es trabajo que el hilo hace
   dentro de la peticion.

**Como se mitigo.** Pool de conexiones HikariCP, activo por defecto, con la
variante anterior conservada detras de un interruptor para que la comparacion
sea repetible con el mismo binario.

**Resultado.** «pendiente»

---

## ¿Que cambiaria del diseno para mejorar el rendimiento?

«pendiente»

**Orientacion: distinga dos categorias.**

**Cambios de configuracion** —tamano del pool, hilos de Tomcat, parametros de la
JVM— mueven el limite. Son baratos, reversibles y su efecto se agota: llega un
punto en que subir un numero solo traslada la cola a otro sitio.

**Cambios de diseno** cambian el limite de sitio:

- **Una operacion de base en lugar de dos.** `existsById` + `save` puede ser un
  `INSERT` con captura de clave duplicada. Elimina la mitad de los viajes a la
  base y, de paso, la ventana de carrera entre la comprobacion y la insercion.
- **Idempotencia explicita.** Hoy reintentar una peticion produce `DUPLICATED`,
  que el cliente no puede distinguir de un conflicto real. Una clave de
  idempotencia permitiria reintentar sin ambiguedad, lo que importa cuando hay
  timeouts bajo carga.
- **Respuesta asincrona.** Si el registro no necesita ser sincrono, aceptar y
  encolar desacopla la latencia percibida de la capacidad de persistencia. Es el
  cambio de mayor impacto y tambien el de mayor coste: cambia el contrato.

**El orden correcto.** Primero medir, despues configurar, y solo entonces
redisenar. Empezar por el rediseno es como se termina reescribiendo la parte que
no era el cuello de botella.

---

## Lo que deja el taller mas alla de este servicio

**Las pruebas de rendimiento no son pruebas funcionales mas grandes.** Buscan una
clase distinta de defecto: propiedades que solo existen cuando hay concurrencia.
El defecto encontrado aqui no esta en la logica —`registerVoter` devuelve el
resultado correcto con y sin pool— sino en el coste de adquirir un recurso
compartido. Ninguna prueba funcional, por exhaustiva que sea, ejercita eso.

**Medir sin observabilidad produce reuniones.** Una prueba de carga sola dice
que algo va mal. Con metricas del servidor dice **que arreglar**. La diferencia
entre el p95 del cliente y el del servidor separa el tiempo de trabajo del
tiempo de espera, y esa separacion es la que convierte un sintoma en una
direccion.

**Medir mal es facil y silencioso.** Seis defectos de instrumentacion aparecieron
al montar esta bateria y cada uno produjo una medicion falsa antes de
detectarse: histogramas sin resolucion, resumenes que se sobrescribian, metricas
que no existian. Ninguno lanzo un error; todos produjeron numeros de aspecto
razonable. Por eso este repositorio versiona los resumenes, registra las
condiciones de cada corrida y **genera** las tablas del informe en lugar de
transcribirlas.

**El estado de prueba es parte del diseno.** La primera corrida limpia y la
segunda dando 100 % de fallos es el recordatorio mas barato de que una prueba
que depende de estado acumulado no es reproducible, y una prueba no reproducible
no es evidencia.

**Un criterio que no rompe el build es una aspiracion.** Los SLO de este taller
viven como `thresholds` dentro de los scripts, no en una tabla que alguien
deberia mirar. Con la contrapartida de que hay que ser deliberado con lo que
bloquea: el escenario de estres esta hecho para incumplir el SLO, y ponerlo como
gate entrenaria al equipo a ignorar el rojo.
