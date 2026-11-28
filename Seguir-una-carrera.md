# Seguir una carrera

*[English](Track-a-race) · **Español***

El **Seguimiento de carrera** vigila los canales de tus pilotos mientras vuelan. Te dice si un problema viene del
canal y si conviene cambiarlo. Mientras funciona **no hay vídeo en la app**, porque el adaptador está midiendo.

![La pestaña Carrera en modo demo: recomienda mover a dos pilotos](img/race-es.png)

*Datos simulados. El demo pone otros dos VTX (emisores de vídeo de drones) emitiendo cerca de R3 y R6.*

## Antes de la carrera

1. [Elige los canales](Elegir-canales) y repártelos.
2. **Fija el canal de cada piloto**, con su sistema correcto (analógico o HDZero). Solo se siguen los canales fijados.
3. Deja el adaptador quieto, donde lleguen bien todas las señales.

## Empezar y parar

Abre la pestaña **Carrera** y elige una de estas formas:

- **Automática:** pulsa **Empezar al salir los pilotos**. Si el análisis está parado, lo arranca. El seguimiento
  empieza cuando emite en sus canales fijados el número de **Pilotos** elegido. *todos* significa uno por canal
  fijado. Para cancelar, vuelve a pulsar el botón.
- **A mano:** pulsa **Empezar el análisis** y, en la salida, marca **Seguimiento de carrera**.

Con **Parar cuando aterricen todos**, el seguimiento termina cuando no se ve a ningún piloto fijado durante cerca de
minuto y medio. Un VTX que siga encendido lo mantiene en marcha. También puedes desmarcar **Seguimiento de carrera**;
el análisis continúa hasta que pulses **Parar**.

## Qué hacer con cada recomendación

Los primeros 10 barridos sirven para aprender cómo está cada canal. Después, mira la columna **Recomendación**:

| Recomendación | Qué hacer |
|---|---|
| **Bien** | Nada |
| **→ F3 (5780 MHz, +19 dB)** | Su canal tiene un problema y hay otro libre claramente mejor. El valor en dB es la mejora estimada. Consulta [cómo cambiarlo](#cambiar-a-un-piloto-de-canal) |
| **No hay canal libre mejor** | Cambiar no ayuda ahora. Cuando acabe la carrera, quita algún fijado o añade bandas |
| **Vídeo flojo: no es el canal** | Revisa las antenas, la potencia del VTX del dron y la distancia |

Deja el ratón sobre la recomendación para ver la causa. El resto de columnas muestra los datos que hay detrás:

| Columna | Qué mide |
|---|---|
| **SNR (mediana / baja)** | La señal habitual y la de los peores momentos |
| **Cortes** | Barridos en los que no se vio al piloto, sin contar el despegue ni el aterrizaje |
| **Intrusos** | Parte de los barridos con la señal de otro encima |
| **Interferencia** | Nivel en su canal, sin contar la señal del piloto |
| **Calidad** | Estimación del vídeo: más es mejor. El peor sale resaltado |

## Cambiar a un piloto de canal

**Aplicar no cambia el canal del VTX del dron.** Solo actualiza el canal fijado en la app.

1. Avisa al piloto. Debe cambiar de canal **en tierra**, cuando sea seguro y el organizador lo permita, y comprobar
   que no hay nadie usando el canal nuevo.
2. Pulsa **Aplicar** o **Aplicar todas**. Para aplicar solo un cambio, haz clic derecho en su fila. Si la app indica
   que antes hay que aplicar los demás, sigue ese orden.
3. El seguimiento de ese piloto vuelve a empezar en el canal nuevo. Los demás conservan sus datos.

No quites ni añadas canales fijados a mano durante la carrera, porque eso reinicia el seguimiento.

## Revisar el historial

![La pestaña Historial en modo demo, por piloto](img/history-es.png)

*Datos simulados del modo demo.*

La pestaña **Historial** guarda los avisos y los cambios de todas las carreras, con un resumen de cada una al parar:

- **Por piloto** pone primero a quien tuvo más problemas. Sus eventos se agrupan en graves, avisos, cambios de canal e
  información.
- **Cronológico** los muestra por orden.

**Copiar** los lleva al portapapeles y **Guardar...** crea un archivo CSV o de texto. **El historial se pierde al
cerrar la app**: guárdalo antes si lo necesitas.

## Lo que no puede ver

- Una interferencia justo debajo de la señal de un piloto que está emitiendo.
- De quién es una señal: si alguien ocupa un canal fijado antes de que salga tu piloto, lo toma por él.
- Lo que reciben unas gafas que están en otro sitio. La app solo mide lo que llega al adaptador.

Los detalles están en
[Canales fijados y seguimiento de carrera](Analizador-de-canales#canales-fijados-y-seguimiento-de-carrera).
