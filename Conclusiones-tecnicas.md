# Conclusiones tecnicas

---

## El hallazgo

`RegistryRepository.getConnection()` era, literalmente:

```java
private Connection getConnection() throws SQLException {
    return DriverManager.getConnection(jdbcUrl, username, password);
}
```

Una **conexion nueva en cada operacion**, sin pool. Y `Registry.registerVoter`
hace dos operaciones por peticion —comprobar si el id existe y guardar—, asi que
cada `POST /register` creaba y destruia **dos conexiones**.

Con 200 usuarios virtuales, cientos de conexiones por segundo. Abrir una
conexion es trabajo que el hilo hace **dentro** de la peticion, no en paralelo:
bajo concurrencia, ese coste fijo se convierte en tiempo de cola para todos los
demas.

---

## Como se llego a el

La cadena importa mas que el resultado, porque es reutilizable:

1. **k6 dice**: el p95 sube con la concurrencia mucho mas de lo que sube el
   throughput. Eso es un sintoma, no una causa. Desde el cliente, todas las
   causas posibles producen el mismo sintoma: una peticion que tarda.
2. **Actuator dice**: el p95 del **servidor** se mantiene bajo. Entonces el
   tiempo no se va atendiendo la peticion.
3. **`tomcat_threads_busy_threads` dice**: los hilos estan ocupados. El tiempo
   se va **esperando**, no calculando.
4. **El codigo dice** que cada operacion abre una conexion.
5. **La prueba**: activar el pool y repetir la medicion sin tocar nada mas.

El paso 5 es el que convierte una hipotesis en un diagnostico. Por eso el
servicio conserva las dos variantes detras de `registry.pool.enabled`: cualquiera
puede repetir la comparacion con el mismo binario.

---

## Por que ninguna prueba anterior lo encontro

| Tipo de prueba | ¿Lo detecta? | Por que |
|---|---|---|
| Unitaria (con mock) | No | no hay conexion que abrir |
| Integracion (un usuario) | No | abrir una conexion a H2 cuesta microsegundos |
| Carga | Si, el sintoma | el coste por peticion se multiplica por la concurrencia |
| Carga + observabilidad | Si, la causa | separa el tiempo de servicio del tiempo de espera |

El defecto **no esta en la logica**: `registerVoter` devuelve exactamente el
resultado correcto en los dos modos. Esta en una propiedad que solo existe
cuando hay concurrencia —el coste de adquirir un recurso compartido— y ninguna
prueba funcional, por exhaustiva que sea, ejercita esa propiedad.

Esa es la conclusion de fondo del taller: **las pruebas de rendimiento no son
pruebas funcionales mas grandes.** Buscan una clase distinta de defecto, y por
eso necesitan instrumentos distintos.

---

## Resultado de la correccion

| Medicion | Sin pool | Con pool | Mejora |
|---|---|---|---|
| p95 cliente en `load` | «pendiente» | «pendiente» | «pendiente» |
| p95 servidor en `load` | «pendiente» | «pendiente» | «pendiente» |
| Throughput en `load` | «pendiente» | «pendiente» | «pendiente» |
| Hilos de Tomcat ocupados (pico) | «pendiente» | «pendiente» | «pendiente» |

**Sobre la magnitud.** H2 en memoria abre conexiones mucho mas baratas que una
base de datos real por red. La mejora medida aqui es un **limite inferior**:
contra PostgreSQL o MySQL, donde abrir una conexion implica handshake de red y
autenticacion, la diferencia seria bastante mayor. La direccion del efecto se
puede extrapolar a produccion; la magnitud no.

---

## Otras conclusiones

### El codigo HTTP no es el resultado

`/register` devuelve `200 OK` para las seis respuestas del dominio. Una prueba
que solo mire el codigo de estado reportaria 0 % de error aunque el servicio
rechazara todos los registros. Es uno de los falsos verdes mas comunes en
pruebas de carga sobre APIs REST, y solo se evita comparando contra el resultado
esperado de cada fila.

Ese es el motivo de que este taller tenga dos scripts y no uno.

### El modelo de carga decide lo que se puede ver

En el modelo cerrado, cuando el sistema se degrada cada usuario virtual envia
**menos** peticiones: la carga se reduce sola justo cuando deberia aumentar, y
la saturacion queda camuflada.

En el modelo abierto la tasa de llegada no cede, la cola crece y k6 descarta
iteraciones. `dropped_iterations` no admite interpretacion benevola: hubo
trabajo que el sistema no alcanzo a recibir.

Medir solo en modelo cerrado da una vision optimista del limite.

### El estado de prueba es parte del diseno

La base H2 vive mientras viva el proceso. Repetir una corrida sin reiniciar hace
que todos los ids esten registrados y que el servicio responda `DUPLICATED` en
lugar de `VALID`. La metrica de fallo se dispara y parece un problema grave
cuando no ha pasado nada.

No se arregla metiendo la marca de tiempo en el id: el campo es un `int` de Java
y con 600 VUs el escenario de estres ya consume la tercera parte del rango. Se
arregla reiniciando, o desplazando el rango a proposito.

Es de las primeras cosas que se rompen al llevar estas pruebas a un entorno
compartido.

### Medir mal es facil y silencioso

Seis defectos de instrumentacion aparecieron al montar esta bateria, y **cada
uno produjo una medicion falsa antes de detectarse**: histogramas sin resolucion
que devolvian siempre el mismo p95, resumenes que se sobrescribian entre
variantes, metricas de Tomcat que no existian, un pool que no aparecia en
Actuator.

Ninguno lanzo un error. Todos produjeron numeros de aspecto razonable. Estan
registrados en `defectos.md` como INST-01 a INST-06, porque una medicion falsa
que nadie cuestiona hace mas dano que no medir.

### Un SLO que no rompe el build es una aspiracion

Los objetivos de este taller estan escritos como `thresholds` dentro de los
scripts. Cuando no se cumplen, k6 termina con codigo 99 y el pipeline falla sin
logica adicional. No hay que acordarse de mirar una tabla.

La contrapartida: el escenario de estres esta disenado para incumplirlos, asi
que no bloquea. Un control que se pone rojo por motivos esperados entrena al
equipo a ignorar el rojo, y eso es peor que no tenerlo.

---

## Compromisos asumidos

| Decision | A favor | En contra |
|---|---|---|
| Generador y servicio en la misma maquina | montaje simple y reproducible por cualquiera | los valores absolutos no son referencia de capacidad |
| H2 en memoria | sin dependencias externas | subestima el efecto del pool |
| Una repeticion por escenario | la bateria cabe en una sesion | no se puede acotar la variacion entre corridas |
| Conservar la variante sin pool | la comparacion es reproducible | dos caminos de codigo que mantener |
| `soak` fuera de la corrida obligatoria | dos horas por escenario | fugas y degradacion por GC quedan sin verificar |

Continua en [Mejoras propuestas](Mejoras-propuestas).
