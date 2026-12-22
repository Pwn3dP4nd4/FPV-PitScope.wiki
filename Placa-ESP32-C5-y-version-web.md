# Placa ESP32-C5 y versión web

*[English](ESP32-C5-board-and-web-version) · **Español***

Una placa **ESP32-C5** puede hacer de receptor en lugar del adaptador RTL8812BU, o junto a él. Es el único receptor de
la [versión web](#la-versión-web), que funciona en el navegador de un ordenador o de un móvil Android.

> Es nuevo y **experimental**: se ha probado con placas del tipo ESP32-C5-DevKitC-1 y con la Seeed Studio XIAO
> ESP32-C5, pero todavía no en una carrera.

## Qué hace la placa

| Función | Con la placa | Con el adaptador |
|---|---|---|
| [Elegir canales de 5,8 GHz](Elegir-canales) y [seguir una carrera](Seguir-una-carrera) | Sí | Sí |
| Escanear la banda y ver vídeo **analógico** | Sí, con poca resolución | Sí |
| Reconocer el vídeo **digital** (HDZero, DJI...) al escanear | No | Sí |
| Ver vídeo **HDZero** | No | Sí |
| [Analizar ELRS de 2,4 GHz](Analizar-ELRS) | No | Sí |

La placa hace **una cosa a la vez**: al empezar el analizador se para el vídeo.

## Qué placa sirve

Cualquier ESP32-C5 con un puerto **USB nativo** y al menos **2 MB de flash**. Necesita el firmware
[pitscope-c5](https://github.com/Pwn3dP4nd4/pitscope-c5-firmware), una variante de ESPsoup hecha para esta app.
ESPsoup también funciona, con menos resolución en el vídeo. El firmware ESP-SDR de serie no sirve: la app dice que la
placa *no tiene un firmware compatible*.

## Instalar el firmware

Solo hace falta una vez, desde un ordenador:

1. En Chrome o Edge, abre el
   [instalador del firmware](https://pwn3dp4nd4.com/FPV-PitScope/c5-firmware/). En la app de escritorio también
   está en **Ayuda → Instalar el firmware del ESP32-C5 (pitscope-c5)**.
2. Conecta la placa por su **USB nativo**, no por el puerto del conversor serie.
3. Pulsa **Conectar e instalar** y elige la placa. Antes de escribir, puedes descargar una copia de toda su memoria.
4. Desenchufa la placa y vuelve a enchufarla.

El instalador no funciona en Chrome para Android. Si prefieres esptool, sigue los pasos del
[README](https://github.com/Pwn3dP4nd4/FPV-PitScope/blob/main/README.es.md#placa-esp32-c5-firmware-pitscope-c5).

## En la app de escritorio

La app busca la placa al conectar, igual que el adaptador. Se pueden usar **hasta cuatro placas** a la vez, y cada
tarea usa una distinta. Por ejemplo, el vídeo con una y el analizador con otra.

- **Receptor:** con el adaptador y alguna placa conectados, el analizador de 5,8 GHz y *Vídeo* tienen un selector
  **Receptor**. En *Automático*, el analizador usa el adaptador si está libre, porque escucha más tiempo y reconoce el vídeo digital.
  Un análisis sigue con el mismo receptor hasta que se para.
- **Mosaico:** **Ver → Mosaico** (tecla **M**) muestra a la vez el vídeo de cada receptor libre. El panel de la
  izquierda controla la imagen resaltada. Haz clic en otra para controlarla.
- **En Linux,** tu usuario tiene que poder abrir el puerto serie: grupo `dialout`, o `uucp` en Arch.

## La imagen de la placa

La placa demodula el vídeo analógico y lo manda por USB con poca resolución y un color aproximado. Sirve para
reconocer un canal y un dron, **no para volar**. El engranaje de abajo a la derecha de la imagen elige:

- **Nítida** (por defecto): más píxeles por línea, pero no llegan todas las líneas en cada imagen.
- **Fluida**: casi todas las líneas, con menos píxeles.
- **Color** o **Blanco y negro**.

Con pitscope-c5, Nítida tiene 128 píxeles por línea y Fluida, 96.

## La versión web

[pwn3dp4nd4.com/FPV-PitScope](https://pwn3dp4nd4.com/FPV-PitScope/) tiene el analizador de 5,8 GHz, el seguimiento
de carrera y el vídeo analógico, siempre con la placa:

- **En un ordenador:** Chrome o Edge.
- **En Android:** Chrome, con la placa en un adaptador **USB-C OTG**.

La primera vez, el navegador pregunta qué placa usar. Después:

- Se puede **instalar como una app** con el botón *Instalar* del navegador. Una vez cargada, funciona **sin red**.
- La pantalla **se queda encendida** mientras hay una placa abierta.
- Si desenchufas la placa y la vuelves a enchufar, **se conecta sola**.
- Los ajustes, tus **pilotos y mangas** y el **historial de carreras** se guardan en el navegador y siguen ahí al
  recargar la página. No puede seguir a un cronometrador [RotorHazard](Seguir-una-carrera#con-rotorhazard).
- El informe de carrera y los archivos exportados se **descargan**. En Android se **comparten**, para mandarlos o
  guardarlos donde quieras.
- Cuando sale una versión nueva, un aviso ofrece ponerla. Si hay una carrera en marcha, espera a que acabe.

En un móvil, las secciones van en una barra abajo:

- **En vertical**, los ajustes del analizador se pliegan encima de la gráfica, y en *Vídeo* la imagen va arriba.
- **En horizontal**, el analizador deja el espectro a la vista y *Vídeo* pone la imagen al lado de sus controles.
- El botón de abajo a la derecha de la imagen la pone en **pantalla completa** y, en Android, en horizontal. Para
  salir, toca otra vez el botón o usa el gesto de volver.
