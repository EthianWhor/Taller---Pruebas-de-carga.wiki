# Pruebas de carga y rendimiento — Registraduria

Wiki del taller de **Testing y Validacion de Software** (Maestria en Ingenieria
de Software, Universidad de La Sabana).

Aqui esta el recorrido completo: que sistema se midio, con que criterios, como
se ejecutaron las pruebas, que se encontro y que se hizo al respecto. El codigo,
los scripts y la evidencia estan en el repositorio.

---

## El sistema bajo prueba

**Registraduria** es un servicio Spring Boot que expone un unico endpoint de
negocio: `POST /register`. Recibe una persona y decide si queda inscrita como
votante.

```json
{ "name": "Ana", "id": 100, "age": 30, "gender": "FEMALE", "alive": true }
```

Responde `200 OK` con una palabra en el cuerpo:

| Respuesta | Significado |
|---|---|
| `VALID` | inscrito |
| `UNDERAGE` | menor de 18 anos |
| `DEAD` | `alive=false` |
| `INVALID_AGE` | edad negativa o mayor de 120 |
| `DUPLICATED` | ese id ya estaba registrado |
| `INVALID` | datos ausentes o id no positivo |

**Detalle que condiciona todo el diseno de las pruebas:** las seis respuestas
llegan con el mismo codigo HTTP, `200 OK`. El resultado de negocio va en el
cuerpo. Una prueba de carga que solo mire el codigo de estado reportaria 0 % de
error aunque el servicio estuviera rechazando el 100 % de los registros. Por eso
este taller mide dos cosas distintas: **cuanto tarda** y **si responde lo
correcto**.

---

## Objetivos de rendimiento

| Indicador | Objetivo |
|---|---|
| Latencia p95 | <= 300 ms |
| Latencia p99 | <= 800 ms |
| Tasa de error HTTP | < 1 % |
| Resultado de negocio incorrecto | < 1 % |
| Throughput de referencia | >= 100 req/s |

Los objetivos no viven solo en esta tabla: estan escritos como `thresholds`
dentro de los scripts de k6. Cuando no se cumplen, k6 termina con codigo 99 y el
pipeline falla solo. Un SLO que unicamente existe en un documento es una
aspiracion; uno que rompe el build es un criterio.

---

## Que se encontro

El hallazgo principal es un cuello de botella de persistencia: el repositorio
abria una **conexion JDBC nueva por operacion**, y como registrar un votante
requiere dos operaciones (comprobar si existe y guardar), cada peticion creaba y
destruia **dos conexiones**.

Es un defecto que ninguna prueba unitaria ni de integracion puede encontrar
—funciona perfectamente con un usuario— y que una prueba de carga detecta pero
no explica. La explicacion vino de las metricas del servidor.

Esta corregido con un pool de conexiones. El detalle completo esta en
[Conclusiones tecnicas](Conclusiones-tecnicas) y en el registro de defectos del
repositorio.

---

## Recorrido de esta wiki

| Pagina | Que responde |
|---|---|
| [Tipos de pruebas](Tipos-de-pruebas) | que mide cada tipo de prueba de rendimiento y cuando usarla |
| [Modelos de carga](Modelos-de-carga) | VUs contra RPS, modelo abierto contra cerrado |
| [Plan de pruebas](Plan-de-pruebas) | alcance, SLO, escenarios, ambiente, riesgos |
| [Ejecucion](Ejecucion) | como se corren las pruebas y como funciona el pipeline |
| [Resultados](Resultados) | las cifras obtenidas |
| [Conclusiones tecnicas](Conclusiones-tecnicas) | que significan y como se diagnostico la causa |
| [Mejoras propuestas](Mejoras-propuestas) | que hacer a continuacion y con que prioridad |
| [Reflexion final](Reflexion-final) | aprendizajes del taller |

---

## Repositorio

URL del repositorio: «pendiente»

| Ruta | Contenido |
|---|---|
| `registraduria/` | el servicio bajo prueba |
| `perf/scripts/` | los escenarios de k6 |
| `perf/data/` | los datasets (500 y 512 filas) |
| `perf/results/` | la evidencia de cada corrida |
| `perf/tools/` | bateria, lectura de Actuator, generador del informe |
| `.github/workflows/perf.yml` | la integracion continua |
