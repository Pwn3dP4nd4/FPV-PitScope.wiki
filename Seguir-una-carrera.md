# Seguir una carrera

*[English](Track-a-race) · **Español***

El **Seguimiento de carrera** vigila los canales de tus pilotos mientras vuelan. Te dice si un problema viene del
canal y, al acabar, a qué canal conviene cambiar a cada piloto **para la próxima carrera**: en plena carrera no se
mueve a nadie. Mientras funciona **no hay vídeo en la app**, porque el adaptador está midiendo.

![La pestaña Carrera en modo demo, al acabar: recomienda cambiar a dos pilotos para la próxima](img/race-es.png)

*Datos simulados. El demo pone otros dos VTX (emisores de vídeo de drones) emitiendo cerca de R3 y R6.*

## Antes de la carrera

1. [Elige los canales](Elegir-canales) y repártelos.
2. **Elige la manga** arriba, o **fija a mano el canal de cada piloto** con su sistema correcto (analógico o HDZero).
   Solo se siguen los canales fijados.
3. Deja el adaptador quieto, donde lleguen bien todas las señales.

### Pilotos y mangas

![La ventana Pilotos y mangas, con cuatro pilotos en una manga](img/heats-es.png)

El **lápiz** que hay junto a **Manga** abre la ventana *Pilotos y mangas*. Añade tus pilotos a la izquierda y una
manga a la derecha, y elige en qué canal vuela cada uno. Se guardan para la próxima vez.

Al elegir una manga se fijan sus canales, y la tabla de la carrera, los consejos, el historial y el informe llaman a
cada piloto por su nombre. Si no hay ninguna elegida, el selector pone **Modo análisis**. Si fijas o quitas un canal a
mano, dejas la manga.

**Historial...**, debajo de los pilotos, enseña cómo le ha ido al piloto elegido de una carrera a otra, con sus canales
del mejor al peor. A diferencia del [historial de carreras](#revisar-el-historial), se conserva al cerrar la app.

### Con RotorHazard

Si cronometras con [RotorHazard](https://github.com/RotorHazard/RotorHazard), la app puede seguirlo: usa los pilotos y
canales de la manga que lleve, su carrera empieza y para a la vez que la del cronometrador, y el informe
muestra [cómo fue el vídeo en cada vuelta](#el-vídeo-de-cada-vuelta). Solo en la app de escritorio.

1. Instala el [plugin de FPV-PitScope](https://github.com/Pwn3dP4nd4/fpvpitscope-rotorhazard#español) en RotorHazard y
   reinícialo. Solo lee: en RotorHazard no cambia nada. Si lo instalaste antes de la v0.23, cámbialo por la versión
   0.2.0: la anterior no da las vueltas.
2. En *Pilotos y mangas*, escribe la dirección del cronometrador (por ejemplo, `192.168.1.50`) y pulsa **Probar
   conexión**. Si falla, te dice por qué: no contesta, falta el plugin o las versiones no coinciden.
3. Elige **RotorHazard** en el selector de manga y pulsa **Empezar el análisis**. Tiene que estar en marcha cuando
   empiece la carrera del cronometrador; si no, esa carrera no se sigue.

En modo práctica, sin manga, fija las frecuencias de los nodos del cronometrador. Si cambias a un piloto de canal,
cámbialo también en RotorHazard: al acabar la carrera, la app vuelve a leer los canales del cronometrador.

Se ha probado con un RotorHazard simulado, todavía no con un cronometrador de verdad.

### Quién falta

![Antes de la carrera: cinco pilotos en el aire, y Dani, que puede estar en R8](img/before-race-es.png)

*Datos simulados.*

Con el análisis en marcha, la tabla de la carrera dice en vivo, antes de empezar, cómo está cada piloto:

| Estado | Qué significa |
|---|---|
| **En el aire** | Se le ve en su canal, con su SNR |
| **Sin ver aún** | No hay nada en su canal |
| **Sin ver aún. ¿En R8?** | No hay nada en su canal, pero en R8 hay una señal del mismo sistema que no es de nadie. Puede que se haya equivocado de canal |

Si el canal de un piloto es malo, el recuadro de encima de la gráfica propone uno mejor que encaje con los demás
(*Mejor en otro canal*). Es solo una sugerencia: no cambia ni la manga ni RotorHazard.

## Empezar y parar

Abre la pestaña **Carrera**. El botón de arriba empieza y para la carrera; su flecha elige cómo empieza:

- **Empezar a mano:** el botón dice **Empezar la carrera**. Púlsalo en la salida (el análisis tiene que estar en
  marcha).
- **Empezar al salir los pilotos:** el botón lo dice, y **Pilotos**, a su lado, elige cuántos tienen que estar
  emitiendo en sus canales fijados (*todos* significa uno por canal fijado). Púlsalo antes de la salida: si el
  análisis está parado, lo arranca, y la carrera empieza sola. Mientras espera, el botón dice **Dejar de esperar**.
- **Parar cuando aterricen todos** (marcado en el mismo menú): la carrera termina sola cuando no se ve a ningún piloto
  fijado durante cerca de minuto y medio. Un VTX que siga encendido la mantiene en marcha.

Durante la carrera el botón dice **Parar la carrera**. Pararla no para el análisis: sigue hasta que pulses **Parar**
arriba.

## La tabla de la carrera

Al empezar la carrera, la tabla cambia. Los primeros 10 barridos sirven para aprender cómo está cada canal. Después,
cada fila muestra, de izquierda a derecha:

| Columna | Qué mide |
|---|---|
| **Canal**, **MHz** | El canal fijado, con el nombre de su piloto si lo tiene |
| **SNR (mediana / baja)** | La señal habitual y la de los peores momentos |
| **Cortes** | Barridos en los que no se vio al piloto, sin contar el despegue ni el aterrizaje |
| **Intrusos** | Parte de los barridos con la señal de otro encima |
| **Interferencia** | Nivel en su canal, sin contar la señal del piloto |
| **Calidad** | Estimación del vídeo: más es mejor. El peor sale resaltado |
| **Recomendación** | Qué hacer (abajo) |

Durante la carrera, la columna **Recomendación** dice cómo va cada canal:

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

Deja el ratón sobre la recomendación para ver la causa. Si hay alguien más en el canal, dice qué tipo de señal es
(analógica, HDZero, DJI o WiFi) y en qué frecuencia.

## Cambiar a un piloto de canal para la próxima carrera

Debajo de la tabla, al acabar la carrera, se resumen los cambios (*Para la próxima carrera: R3 → F3, R6 → B6*), con
**Aplicar** al lado. También quedan en el Historial y en el informe. **Aplicar no cambia el canal del VTX del dron.**
Solo actualiza los canales fijados en la app.

1. Avisa al piloto. Debe cambiar de canal **en tierra**, antes de la próxima carrera, y comprobar que no hay nadie
   usando el canal nuevo.
2. Pulsa **Aplicar** o **Aplicar todas**. Para aplicar solo un cambio, haz clic derecho en su fila. Si la app indica
   que antes hay que aplicar los demás, sigue ese orden.
3. La próxima carrera ya sigue los canales nuevos. Si habías elegido una manga guardada, también se actualiza.

No quites ni añadas canales fijados a mano durante la carrera, porque eso reinicia el seguimiento.

## Revisar el historial

![El historial, por piloto](img/history-es.png)

*Datos simulados.*

En la pestaña **Carrera**, los botones **En vivo** e **Historial**, a la derecha, cambian entre la carrera y su
historial: los avisos y los cambios de todas las carreras, con un resumen de cada una al parar. Su fila de arriba, de
izquierda a derecha:

- **Qué carrera** ver: cada una con su número, hora de salida y pilotos, o **Todas las carreras**.
- **Por piloto** o **Cronológico**:
  - **Por piloto** pone primero a los pilotos que tuvieron problemas, del peor vídeo al mejor; los que no se vieron
    nunca van detrás. Sus eventos se agrupan en graves, avisos, cambios de canal e información. Al lado, quién tuvo
    más problemas y quién ninguno.
  - **Cronológico** muestra todos los eventos por orden.
- **Informe...**, la carpeta, el engranaje y la flecha, explicados [más abajo](#el-informe-de-carrera).

Además de las recomendaciones, apunta:

- **Vídeo degradado, con imagen.** Cuando el vídeo de un piloto analógico empeora, la app guarda una imagen de su
  peor momento. Es lo que recibió el adaptador en boxes, no lo que vio el piloto en las gafas. Haz clic para verla en
  grande.
- **Cortes.** Cuando un piloto desaparece a media carrera y vuelve, el Historial apunta desde cuándo no se le veía y
  cuánto duró. Menos de 30 s sin verlo no cuenta, ni antes de despegar ni después de aterrizar.

### El informe de carrera

![Un informe de carrera: las tarjetas de arriba, la gráfica con todos los pilotos y la tabla que los compara](img/report-es.png)

*Datos simulados: a Ana le empeora el vídeo en su segunda vuelta.*

**Informe...** pregunta el formato: **Página web (HTML)...**, que se abre en el navegador, o **PDF...**, para imprimirlo o
enviarlo. El contenido es el mismo. (En la v0.23 de escritorio, **PDF** es un botón aparte, al lado.) De cada carrera,
lleva:

- Tarjetas arriba: el peor vídeo, cuántos vídeos degradados, los cambios de canal para la próxima carrera y los
  pilotos sin problemas.
- **Todos los pilotos** juntos: una gráfica de SNR con un color por piloto, y una tabla con el buen vídeo de cada uno, su
  SNR, su calidad, sus vídeos degradados, el tiempo sin verlo y los intrusos. *Buen vídeo* es cuántos de sus barridos
  llegaron a 25 dB o más sin nadie más en su canal. En la página web, pulsa un nombre para ver solo a ese piloto, y
  pasa el ratón por una gráfica para ver la SNR de ese momento.
- De cada piloto: sus números (SNR, calidad, barridos sin verlo de cuántos, intrusos, interferencia), cuándo se le
  vio por última vez, a qué canal cambiarlo para la próxima carrera y si se aplicó, y una **gráfica de SNR** a lo
  largo de la carrera, con los vídeos degradados (rojo), los cortes (gris) y los barridos con alguien más en su canal
  (puntos naranjas). Un piloto que voló a más de 3 MHz de su canal lleva un termómetro (un VTX que se calienta se
  desvía), y se dice qué señal ajena pisaba su canal, con su tipo y su frecuencia.
- Cada vídeo degradado con su imagen (clic para ampliarla) y cada corte, de qué hora a qué hora.
- La cronología al final, con los cortes y los vídeos degradados a la hora en que empezaron.

Si a un piloto no se le vio nunca, dice a qué puede deberse: su VTX estaba apagado, en otro canal o fuera del alcance
del adaptador.

Con **Todas las carreras** empieza por un **resumen por canal**: un canal por fila y una carrera por columna, con la
calidad del vídeo, *nunca visto* o *→ R2* si se movió a su piloto, en cuántas carreras tuvo problemas y su calidad
mediana. Así se ve de un vistazo qué canales evitar la próxima vez.

Si una carrera siguió más de 2 minutos sin ver a nadie, su subtítulo lo dice: nadie la paró.

### El vídeo de cada vuelta

![El apartado de Ana en el informe: su gráfica de SNR, la tabla de vueltas, con la mejor y la de peor vídeo marcadas, y la imagen de su vídeo degradado](img/laps-es.png)

Si la app sigue a [RotorHazard](#con-rotorhazard), cada piloto tiene también una tabla con sus vueltas: el tiempo, la SNR
habitual y la más baja, cuánto de la vuelta tuvo buen vídeo, y sus cortes e intrusos. La **mejor vuelta** y la de **peor
vídeo** salen marcadas.

- La app mide a cada piloto más o menos una vez cada 3 segundos. Si una vuelta tiene menos de 4 medidas, pone **pocos
  datos** en vez de una nota. Es normal en vueltas de menos de unos 12 segundos.
- Si corriges una vuelta en RotorHazard al acabar la carrera, antes de guardarla o borrarla allí, genera otra vez el
  informe: el que se guardó solo al acabar no cambia.
- Es el vídeo que recibió el adaptador en boxes, no lo que vio el piloto en las gafas.

### Guardar automáticamente

El **engranaje** junto a **Informe...** guarda **su informe**, **su informe en PDF** y/o **sus datos (CSV e imágenes)** al acabar cada
carrera, en *Documentos/FPV-PitScope/carreras* (se puede cambiar la carpeta). El informe se guarda por defecto. Si se
guardan el informe y los datos, el informe enlaza las imágenes de la carpeta de los datos en lugar de llevarlas otra vez: deja la
carpeta junto al informe.

El botón de la **carpeta**, a la izquierda del engranaje, lista los informes guardados antes y abre el que elijas
(*Otro informe...* busca uno en otro sitio). Si la carrera ya tiene su página web, al elegir ese formato
en **Informe...** pregunta si abrirla o generar otra.

La **flecha** de al lado abre el historial en su propia ventana, con más sitio para las imágenes; el mismo botón lo
devuelve a su sitio.

### Copiar, exportar y limpiar

Los botones de abajo:

- **Copiar como texto** lleva al portapapeles la carrera que se ve.
- **Exportar...** crea un archivo CSV o de texto. En los vídeos degradados y los cortes, el CSV lleva las columnas
  *Desde* y *Duración (s)*, y el texto acaba cada línea con su intervalo.
- **Limpiar historial** quita las carreras terminadas y sus imágenes. Pregunta antes, porque no se puede deshacer.

**El historial se pierde al cerrar la app**, pero el informe de cada carrera ya se ha guardado, salvo que lo hayas
desactivado. En la [versión web](Placa-ESP32-C5-y-version-web#la-versión-web) el historial sigue ahí al recargar la
página.

## Lo que no puede ver

- Una interferencia justo debajo de la señal de un piloto que está emitiendo.
- De quién es una señal: si alguien ocupa un canal fijado antes de que salga tu piloto, lo toma por él.
- Lo que reciben unas gafas que están en otro sitio. La app solo mide lo que llega al adaptador.

Los detalles están en
[Canales fijados y seguimiento de carrera](Analizador-de-canales#canales-fijados-y-seguimiento-de-carrera).
