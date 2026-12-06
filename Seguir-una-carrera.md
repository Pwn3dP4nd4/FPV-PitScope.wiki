# Seguir una carrera

*[English](Track-a-race) · **Español***

El **Seguimiento de carrera** vigila los canales de tus pilotos mientras vuelan. Te dice si un problema viene del
canal y, al acabar, a qué canal conviene cambiar a cada piloto **para la próxima carrera**: en plena carrera no se
mueve a nadie. Mientras funciona **no hay vídeo en la app**, porque el adaptador está midiendo.

![La pestaña Carrera en modo demo, al acabar: recomienda cambiar a dos pilotos para la próxima](img/race-es.png)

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

Los primeros 10 barridos sirven para aprender cómo está cada canal. Después, mira la columna **Recomendación**.
Durante la carrera dice cómo va cada canal:

| Recomendación | Qué significa |
|---|---|
| **Bien** | Nada que hacer |
| **Problema del canal** | Su canal tiene interferencia, Wi-Fi o a alguien emitiendo encima. A qué canal cambiarlo se dice al acabar |
| **Vídeo degradado: no es el canal** | Revisa las antenas, la potencia del VTX del dron y la distancia |

Al parar la carrera, con todo lo medido, dice qué hacer **para la próxima**:

| Recomendación | Qué hacer |
|---|---|
| **→ F3 (5780 MHz, +19 dB)** | Hay otro canal libre claramente mejor. El valor en dB es la mejora estimada. Consulta [cómo cambiarlo](#cambiar-a-un-piloto-de-canal-para-la-próxima-carrera) |
| **No hay canal libre mejor** | Cambiar no ayudaría: quita algún fijado o añade bandas |

Deja el ratón sobre la recomendación para ver la causa. El resto de columnas muestra los datos que hay detrás:

| Columna | Qué mide |
|---|---|
| **SNR (mediana / baja)** | La señal habitual y la de los peores momentos |
| **Cortes** | Barridos en los que no se vio al piloto, sin contar el despegue ni el aterrizaje |
| **Intrusos** | Parte de los barridos con la señal de otro encima |
| **Interferencia** | Nivel en su canal, sin contar la señal del piloto |
| **Calidad** | Estimación del vídeo: más es mejor. El peor sale resaltado |

## Cambiar a un piloto de canal para la próxima carrera

Las recomendaciones de cambio salen **al acabar la carrera**, debajo de la tabla (*Para la próxima carrera: R3 → F3,
R6 → B6*), y también quedan en el Historial y en el informe. **Aplicar no cambia el canal del VTX del dron.** Solo
actualiza los canales fijados en la app.

1. Avisa al piloto. Debe cambiar de canal **en tierra**, antes de la próxima carrera, y comprobar que no hay nadie
   usando el canal nuevo.
2. Pulsa **Aplicar** o **Aplicar todas**. Para aplicar solo un cambio, haz clic derecho en su fila. Si la app indica
   que antes hay que aplicar los demás, sigue ese orden.
3. La próxima carrera ya sigue los canales nuevos.

No quites ni añadas canales fijados a mano durante la carrera, porque eso reinicia el seguimiento.

## Revisar el historial

![La pestaña Historial en modo demo, por piloto](img/history-es.png)

*Datos simulados del modo demo.*

La pestaña **Historial** guarda los avisos y los cambios de todas las carreras, con un resumen de cada una al parar.
Arriba se elige qué carrera ver (cada una con su número, hora de salida y pilotos) o **Todas las carreras**. El botón
de la flecha abre el historial en su propia ventana, con más sitio para las imágenes.

- **Por piloto** pone primero a los pilotos que tuvieron problemas, del peor vídeo al mejor; los que no se vieron
  nunca van detrás. Sus eventos se agrupan en graves, avisos, cambios de canal e información.
- **Cronológico** muestra todos los eventos por orden.

Lo que apunta además de las recomendaciones:

- **Vídeo degradado, con imagen.** Cuando el vídeo de un piloto analógico empeora, la app guarda una imagen de su
  peor momento. Es lo que recibió el adaptador en boxes, no lo que vio el piloto en las gafas. Haz clic para verla en
  grande.
- **Cortes.** Cuando un piloto desaparece a media carrera y vuelve, el Historial apunta desde cuándo no se le veía y
  cuánto duró. Menos de 30 s sin verlo no cuenta, ni antes de despegar, ni después de aterrizar, ni mientras cambia
  de canal.

**Copiar como texto** lleva la carrera al portapapeles y **Exportar...** crea un archivo CSV o de texto. En los vídeos
degradados y los cortes, el CSV lleva las columnas *Desde* y *Duración (s)*, y el texto acaba cada línea con su
intervalo.

### El informe de carrera

**Informe...** crea una página web (se abre en el navegador; se puede enviar o imprimir a PDF) con, de cada carrera:

- Tarjetas arriba: el peor vídeo, cuántos vídeos degradados, los cambios de canal para la próxima carrera y los
  pilotos sin problemas.
- De cada piloto: sus números (SNR, calidad, barridos sin verlo de cuántos, intrusos, interferencia), cuándo se le
  vio por última vez, a qué canal cambiarlo para la próxima carrera y si se aplicó, y una **gráfica de SNR** a lo
  largo de la carrera, con los vídeos degradados (rojo), los cortes (gris) y los barridos con alguien más en su canal
  (puntos naranjas).
- Cada vídeo degradado con su imagen (clic para ampliarla) y cada corte, de qué hora a qué hora.
- La cronología al final, con los cortes y los vídeos degradados a la hora en que empezaron.

Con **Todas las carreras** empieza por un **resumen por canal**: un canal por fila y una carrera por columna, con la
calidad del vídeo, *nunca visto* o *→ R2* si se movió a su piloto, en cuántas carreras tuvo problemas y su calidad
mediana. Así se ve de un vistazo qué canales evitar la próxima vez.

Si una carrera siguió más de 2 minutos sin ver a nadie, su subtítulo lo dice: nadie la paró.

### Guardar automáticamente

El engranaje junto a **Informe...** guarda **su informe** y/o **sus datos (CSV e imágenes)** al acabar cada carrera,
en *Documentos/FPV-PitScope/carreras* (se puede cambiar la carpeta). Si se guardan los dos, el informe enlaza las
imágenes de la carpeta de los datos en lugar de llevarlas otra vez: deja la carpeta junto al informe.

**El historial se pierde al cerrar la app**: guárdalo o activa el guardado automático si lo necesitas.

## Lo que no puede ver

- Una interferencia justo debajo de la señal de un piloto que está emitiendo.
- De quién es una señal: si alguien ocupa un canal fijado antes de que salga tu piloto, lo toma por él.
- Lo que reciben unas gafas que están en otro sitio. La app solo mide lo que llega al adaptador.

Los detalles están en
[Canales fijados y seguimiento de carrera](Analizador-de-canales#canales-fijados-y-seguimiento-de-carrera).
