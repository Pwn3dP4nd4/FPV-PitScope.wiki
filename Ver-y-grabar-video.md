# Ver y grabar vídeo

*[English](Watch-and-record-video) · **Español***

Todo esto se hace en la sección **Vídeo** de la barra lateral.

![La sección Vídeo en modo demo](img/video-es.png)

## Buscar pilotos

1. Pulsa **Escanear 5,8 GHz**. El barrido completo son 29 pasos y en Windows tarda unos 26 s.
2. Cada piloto encontrado sale en una tarjeta con su canal, su frecuencia, el sistema (NTSC, PAL o HDZero) y su
   **SNR**.
3. Al terminar, la app muestra el piloto analógico con más señal. Haz clic en otra tarjeta para ver ese piloto.

Los pilotos **HDZero** también salen, con el nombre en cursiva, y se pueden ver: haz clic en su tarjeta. La imagen
lleva su OSD, dibujado como en las gafas HDZero. Se recibe a 40 MS/s, así que hace falta un puerto **USB 3**. La app
reconoce sola el modo del VTX: 720p60, 960x720p60, 540p90, 540p60 (el estrecho) o 1080p30. Si usa otro, avisa de que no
se puede mostrar. Con un VTX real solo se ha probado 720p60.

La SNR indica cuánto destaca la señal sobre el ruido. Cuanto más alta, mejor:

| Color | SNR | Orientación |
|---|---|---|
| Verde | 18 dB o más | Buena |
| Amarillo | de 12 a 18 dB | Justa |
| Rojo | menos de 12 dB | Floja |

Los colores son orientativos; lo que cuenta es la imagen.

### Escanear solo algunos canales

El engranaje **⚙** abre la lista de canales que se escanean. Una sola banda tarda unos 3 s. La app recuerda la
selección y el botón indica cuántas frecuencias hay marcadas (*Escanear 8 canales*). Si un piloto no aparece,
comprueba primero que su canal esté marcado. Con **Todos** se barre el rango completo, incluidas las frecuencias no
estándar.

### Ir directamente a un canal

Elige el canal en **Canal manual...**, debajo de la lista. No hace falta escanear.

### Por qué pone *R4/A6/B3*

Varias bandas tienen canales casi en la misma frecuencia y la medida puede desviarse de 1 a 3 MHz. Con la frecuencia
sola no se sabe cuál es, así que salen todos los posibles. **Haz clic derecho en la tarjeta** y elige el tuyo. La app
lo recuerda y lo usa también en la imagen, en los nombres de archivo y en el analizador. Si eliges el canal en
*Canal manual...*, también queda elegido.

## Ver la imagen

La línea sobre el vídeo (el **OSD**) muestra el canal, la frecuencia, la SNR y el sistema:

- **B/N**: la imagen llega en blanco y negro.
- **sin sincronismo**: hay un canal sintonizado, pero no se consigue formar la imagen.
- **SIN SEÑAL**: han dejado de llegar imágenes. Se indica hace cuánto llegó la última.

En el menú **Ver** puedes cambiar:

- **Forma de la imagen**: *4:3* (lo normal en analógico), *16:9* (para cámaras en modo panorámico) o *Estirar a la
  ventana*. Si todo se ve achatado o alargado, prueba otra.
- **Recortar los bordes**: oculta un 3 % por cada lado, donde la imagen analógica suele verse sucia.
- **Pantalla completa**.

El botón redondo de abajo a la derecha de la imagen también la pone en pantalla completa, y sigue a la vista para
salir.

**Parar** deja de recibir el canal. **Desconectar** libera el adaptador.

### VTX fuera de la frecuencia sintonizada

Si la imagen analógica sigue enganchada 5 s con el VTX a **3 MHz o más** de la frecuencia sintonizada, un aviso
encima del vídeo dice dónde parece estar. Pasa cuando el VTX está en un canal cercano (F4 y R5, por ejemplo, están a
6 MHz y uno puede engancharse en el otro), y también cuando un VTX se desvía porque se ha calentado demasiado: el
termómetro lo recuerda. **Sintonizar** va a esa frecuencia; **Ignorar** quita el aviso hasta que se sintonice otra. La
app nunca cambia de frecuencia por su cuenta.

Con una [placa ESP32-C5](Placa-ESP32-C5-y-version-web) como receptor, la imagen tiene menos resolución y el engranaje
de al lado del botón de pantalla completa elige su calidad y su color. **Ver → Mosaico** (**M**) muestra todos los
receptores a la vez.

## Capturas y vídeos

| | Captura (**S**) | Grabar vídeo (**R**) |
|---|---|---|
| Formato | PNG | MP4, unos 60 MB por minuto |
| Carpeta | `Imágenes/FPV-PitScope` | `Vídeos/FPV-PitScope` |
| OSD de la app | No se incluye | No se incluye |

Los archivos llevan la fecha, la hora y el canal, por ejemplo `fpv-20261128-183000-R4.mp4`. Si hay varios canales
posibles, aparecen todos. Las carpetas se cambian en **Archivo → Carpeta de capturas** o **Carpeta de vídeos →
Cambiar...**.

- **Para empezar o parar una grabación**, pulsa *Grabar vídeo* o **R**. Mientras graba, el botón se pone rojo con el
  tiempo y sobre la imagen parpadea **● REC**.
- **Si se pierde la señal**, la grabación sigue, pero el tiempo sin imagen no queda en el vídeo.
- **Si la app se cierra de golpe**, solo se pierde el último instante.
- **Espacio en disco:** hacen falta al menos 500 MB libres para empezar. La grabación se para sola, con un aviso, si
  quedan menos de 100 MB.

La captura y la grabación solo están disponibles mientras ves un canal.

## Atajos de teclado

Estos solo funcionan en la sección **Vídeo**:

| Tecla | Qué hace |
|---|---|
| **F**, **F11** o doble clic en la imagen | Pantalla completa |
| **Esc** | Salir de pantalla completa |
| **O** | Mostrar u ocultar el OSD de la app |
| **S** | Captura |
| **R** | Empezar o parar la grabación |
| **Av Pág** / **Re Pág** | Ver el piloto siguiente / anterior de la lista |
| **M** | Mosaico, con varios receptores |

En todas las secciones, **Ctrl+1**, **Ctrl+2** y **Ctrl+3** abren *Canales 5,8 GHz*, *ELRS* y *Vídeo*, y **F5**
empieza o para el análisis del analizador que está en pantalla.

¿No se ve bien? Consulta [Solución de problemas](Solucion-de-problemas).
