# Ajustes y archivos

*[English](Settings-and-files) · **Español***

Los ajustes se guardan solos y se recuerdan al volver a abrir la app.

## Menús

| Menú | Opción | Para qué sirve |
|---|---|---|
| **Archivo** | *Hacer una captura* y *Empezar a grabar vídeo* | Lo mismo que los botones y las teclas **S** y **R** |
| | *Carpeta de capturas* y *Carpeta de vídeos* | Abrir o cambiar las carpetas |
| | *Abrir carpeta de grabaciones* | Las grabaciones IQ (solo en modo desarrollador) |
| | *Abrir carpeta del log* | Encontrar el registro para [pedir ayuda](Solucion-de-problemas#pedir-ayuda) |
| | *Crear acceso directo en el escritorio* e *Instalar driver del adaptador* | Solo en Windows |
| **Ver** | *Forma de la imagen*, *Recortar los bordes* y *Pantalla completa* | Cambiar [cómo se ve el vídeo](Ver-y-grabar-video#ver-la-imagen) |
| | *Mosaico* (**M**) | La imagen de todos los receptores a la vez, con una [placa ESP32-C5](Placa-ESP32-C5-y-version-web#en-la-app-de-escritorio) |
| | *Tema* | *Sistema*, *Claro* u *Oscuro* |
| | *Colores para daltónicos* | Azul, amarillo y rojo, y marcas de canal con distinta forma |
| **Opciones** | *Conectar el adaptador al abrir* | Activado por defecto |
| | *Al entrar en Vídeo por primera vez* | *Volver al último canal visto* o *Escanear las bandas* |
| | *Modo desarrollador* y *Modo experimental* | Consulta los apartados siguientes |
| | *Buscar versiones nuevas* | Activado por defecto: el [aviso de actualización](Primeros-pasos#6-actualizaciones) |
| **Idioma** | *Idioma del sistema*, *English* o *Español* | Cambia al momento |
| **Ayuda** | *Manual y código (GitHub)* y *Acerca de FPV-PitScope* | Estos manuales, y la versión |
| | *Instalar el firmware del ESP32-C5 (pitscope-c5)* | Abre el [instalador del firmware](Placa-ESP32-C5-y-version-web#instalar-el-firmware) |

## Dónde está cada cosa

| Qué | Windows | Linux |
|---|---|---|
| Ajustes | `%APPDATA%\FPV-PitScope\FPV-PitScope.ini` | `~/.config/FPV-PitScope/FPV-PitScope.ini` |
| Log | `%LOCALAPPDATA%\FPV-PitScope\FPV-PitScope.log` | `~/.local/share/FPV-PitScope/FPV-PitScope.log` |
| Capturas | `Imágenes/FPV-PitScope` | La misma, en tu carpeta de imágenes |
| Vídeos | `Vídeos/FPV-PitScope` | La misma, en tu carpeta de vídeos |
| Grabaciones IQ | `Documentos/FPV-PitScope` | La misma, en tu carpeta de documentos |
| Informes y datos de carrera | `Documentos/FPV-PitScope/carreras` | La misma, en tu carpeta de documentos |
| [Mediciones compartidas](Elegir-canales#compartir-una-medición) | `Documentos/FPV-PitScope/mediciones`, o la última carpeta que elegiste | La misma, en tu carpeta de documentos |

Puedes cambiar las carpetas de capturas y vídeos desde el menú **Archivo**, y la de los informes de carrera desde el
engranaje del [Historial](Seguir-una-carrera#guardar-automáticamente). Para volver a los ajustes iniciales,
**cierra la app** y cambia el nombre del `.ini`. Así puedes recuperar los anteriores si los necesitas. Esto también
olvida los canales fijados y los elegidos con clic derecho.

## Modo desarrollador

Está pensado para diagnosticar problemas y analizar la señal. No hace falta para ver vídeo. Añade:

- **Muestreo**: 20 MS/s por defecto en Windows y 40 en Linux. La imagen es la misma. Para ver a 40 MS/s hacen falta
  USB 3 y un equipo rápido.
- **Ganancia**: automática (*AGC*) o fija.
- **Datos del receptor**: chip, USB, imágenes por segundo, datos perdidos y otros.
- **Grabar IQ 5 s**: guarda la señal de radio sin procesar, **no un vídeo**. Ocupa unos 400 MB a 20 MS/s o 800 MB a
  40 MS/s. Se guarda en un archivo `.cs16` con los datos de la grabación en un `.json`. El `.sigmf-meta` permite
  abrirla en inspectrum, GNU Radio o Universal Radio Hacker.

Al desactivarlo, el muestreo y la ganancia vuelven a sus valores por defecto.

## Modo experimental

Los pilotos HDZero se listan siempre y se pueden ver (consulta [Ver y grabar vídeo](Ver-y-grabar-video#buscar-pilotos)).
Este modo añade a la lista del escaneo **otras señales digitales**, como DJI. Salen en cursiva desde
el siguiente escaneo. Sirve para saber qué canales están ocupados, **pero su vídeo no se puede ver**.

Su detección solo se ha probado con señales sintéticas, **no con drones reales**. Puede fallar o confundir una señal
con otra, así que no la uses como única prueba de que un canal está libre. Los detalles están en el
[README](https://github.com/Pwn3dP4nd4/FPV-PitScope/blob/main/README.es.md#hdzero).

## Opciones de línea de comandos

No hacen falta para el uso normal.

| Opción | Qué hace |
|---|---|
| `--demo` | Usa vídeo y pilotos simulados, sin adaptador |
| `--auto` | Conecta y escanea al abrir |
| `--watch 5800` | Conecta y muestra esa frecuencia, en MHz |
| `--no-connect` | No conecta al abrir |
| `--rate 20` o `--rate 40` | Muestreo para ver vídeo, en MS/s |
| `--fullscreen` | Abre a pantalla completa |
| `--lang es`, `en` o `system` | Cambia el idioma y lo guarda |
| `--verbose` | Guarda más detalles en el log |

Por ejemplo, en PowerShell y desde la carpeta de la app:

```powershell
.\FPV-PitScope.exe --watch 5800 --fullscreen
```
