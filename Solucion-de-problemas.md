# Solución de problemas

*[English](Troubleshooting) · **Español***

## No se pudo abrir el adaptador

Lee primero el mensaje que aparece en la sección **Vídeo**. Después comprueba lo siguiente:

1. El adaptador es uno de los [compatibles](Primeros-pasos#1-qué-necesitas).
2. Está enchufado directamente a un puerto USB 3.
3. No lo está usando otro programa ni otra ventana de la app.

**En Windows:**

1. Elige **Archivo → Instalar driver del adaptador (WinUSB)...**. Lee el resultado en la ventana de PowerShell.
2. Cierra la app, desenchufa y vuelve a enchufar el adaptador, y abre la app.
3. Para ver qué driver tiene, abre PowerShell en la carpeta de la app y ejecuta:

   ```powershell
   powershell -ExecutionPolicy Bypass -File driver\windows-driver.ps1 -Status
   ```

   Debe poner `OK (WinUSB)`.
4. Si tienes UsbDk, desinstálalo y **reinicia el PC**.

Si la app dice que el instalador del driver no es el de su versión o se ha modificado, descarga otra vez el zip y
descomprímelo entero en una carpeta nueva.

**En Linux:** instala la [regla udev](Primeros-pasos#3-instalar-en-linux) y vuelve a enchufar el adaptador. La regla da
acceso a quien tiene la sesión abierta en el propio equipo, así que por SSH puede no funcionar.

## La imagen se corta cada pocos segundos

En algunos controladores USB 3 el adaptador se atasca. La app se recupera sola, pero la imagen se corta. **Prueba otro
puerto**:

1. Usa un puerto USB 3 trasero de la placa base, sin hub, alargador ni puertos frontales.
2. Mejor si el puerto depende del controlador USB de la **CPU** y no comparte controlador con el ratón, el teclado o
   el audio. El manual de la placa suele indicar cuáles son.
3. Si has activado el **Modo desarrollador**, elige **20 MS/s**.

En un PC con placa AMD, en unos 5 minutos hubo unos 26 atascos en un puerto del chipset y ninguno en uno de la CPU.
Las pruebas están en
[Windows y USB](https://github.com/Pwn3dP4nd4/FPV-PitScope/blob/main/docs/windows-usb.md#5-cortes-del-flujo-según-el-puerto-usb-3).

## Aviso de USB 2

La app intenta pasar el adaptador a USB 3 al conectarlo. Si sigue en USB 2, prueba otro puerto USB 3 sin hub ni
alargador. En Windows, comprueba también que UsbDk no esté instalado. En USB 2 el muestreo queda limitado a 20 MS/s o
menos.

## El adaptador se ha desconectado

Vuelve a enchufarlo: la app se reconecta sola. Si no lo hace, pulsa **Conectar adaptador**. Si conecta pero no llegan
datos, **desenchúfalo unos segundos**. El chip puede quedarse bloqueado y reiniciar solo la app no lo arregla.

## El escaneo no encuentra mi dron

1. Comprueba que el VTX (el emisor de vídeo **del dron**) es **analógico o HDZero** y de 5,8 GHz, y que está encendido y
   emitiendo. Algunos no emiten o bajan la potencia hasta que se arma el dron (*pit mode*). **No lo armes para
   probarlo con las hélices puestas.**
2. Abre el **⚙** y pulsa **Todos**. Puede que el canal de tu VTX no esté marcado.
3. Elige el canal en **Canal manual...**.
4. Cambia la distancia entre el dron y el adaptador. Muy lejos llega poca señal; si el dron está muy cerca, su
   VTX puede saturar el adaptador.

Para ver un piloto HDZero hace falta un puerto USB 3 (se recibe a 40 MS/s). Otros sistemas
digitales, como DJI, solo aparecen con el [modo experimental](Ajustes-y-archivos#modo-experimental) y nunca se ve su
vídeo.

## RotorHazard no se conecta

En la ventana *Pilotos y mangas*, pulsa **Probar conexión** y lee lo que sale debajo:

- **No contesta:** comprueba la dirección y que el ordenador está en la red del cronometrador. Sin puerto, la app usa
  el 5000.
- **Falta el plugin:** instálalo en RotorHazard y reinícialo ([cómo](Seguir-una-carrera#con-rotorhazard)).
- **Las versiones no coinciden:** actualiza la app o el plugin.

La versión web no puede conectarse a RotorHazard.

## La imagen se ve mal

| Qué pasa | Qué probar |
|---|---|
| Nieve o **sin sincronismo** | Comprueba el canal, acerca el dron y revisa la antena de su VTX. Si el dron está muy cerca del adaptador, aléjalo |
| **SIN SEÑAL** | Comprueba que el VTX del dron sigue encendido y en el mismo canal |
| Blanco y negro (**B/N**) | Prueba con más señal y revisa la cámara |
| Imagen achatada o alargada | Cambia **Ver → Forma de la imagen** |
| Faltan los bordes | Desactiva **Ver → Recortar los bordes** |
| Sale otro piloto | Comprueba el canal de tu VTX y elige el tuyo en la lista |
| Va mal solo en un canal | Busca interferencias con el [analizador](Elegir-canales) |

## No hay vídeo y el panel está desactivado

Hay un analizador en marcha. En la sección **Vídeo**, pulsa **Parar el análisis**. Después, haz clic en un piloto o
elige un canal.

## No funcionan los atajos

**F**, **S**, **R**, **O**, **M** y **Av Pág / Re Pág** solo funcionan en la sección **Vídeo**. Además, para usar **S**
y **R** hay que estar viendo un canal. **Ctrl+1/2/3** y **F5** funcionan en todas las secciones.

## No puedo grabar vídeo

- **El botón está desactivado:** tienes que estar viendo un canal. Si ya lo estás, deja el ratón sobre el botón para
  ver si esta versión no puede grabar.
- **Hay poco espacio:** hacen falta 500 MB libres para empezar. Libera espacio o cambia la carpeta en
  **Archivo → Carpeta de vídeos**.
- **Windows "N":** instala el *Media Feature Pack* de Microsoft.
- **Linux, si has compilado la app:** instala las bibliotecas de desarrollo de FFmpeg y vuelve a compilar.

## Los resultados del analizador no cuadran

- **Los canales cambian al principio:** es normal. En 5,8 GHz espera al menos un minuto.
- **Tu VTX sale como ocupado:** [fíjalo o márcalo](Elegir-canales#pilotos-en-el-aire) según el caso.
- **Las gafas reciben otra cosa:** la app mide donde está el adaptador. Acércalo al lugar de recepción.
- **Una emisora cercana transmite con mucha potencia:** puede saturar el adaptador. El analizador de 5,8 GHz avisa si
  el suelo de ruido de toda la banda sube durante el análisis, pero no si la emisora ya estaba encendida al empezar.
  Aléjala.
- **ELRS ve muchas señales que saltan:** apaga tu emisora y tu receptor, y vuelve a medir.

## Dice que la app ya está abierta

Solo puede haber una copia abierta, porque solo una puede usar el adaptador. La ventana que ya estaba abierta pasa al
frente: usa esa. Si no la encuentras, búscala en la barra de tareas.

## La placa ESP32-C5 no se conecta

- **"No tiene un firmware compatible":** instala pitscope-c5 con el
  [instalador del firmware](Placa-ESP32-C5-y-version-web#instalar-el-firmware).
- Usa el puerto **USB nativo** de la placa, no el del conversor serie.
- **En Linux,** añade tu usuario al grupo `dialout` (`uucp` en Arch) y vuelve a iniciar sesión.
- **En el navegador,** usa Chrome o Edge en un ordenador, o Chrome en Android. Los demás navegadores no pueden abrir
  la placa.

## No veo el menú en Linux

En las versiones actuales está dentro de la ventana, también con el menú global de KDE. Si no aparece, comprueba que
no tienes la variable `KP_GLOBAL_MENU=1` y actualiza la app.

## Desinstalar el driver de Windows

Esto quita el driver de la app y su certificado. Cierra la app, abre **PowerShell como administrador**, ve a la
carpeta de la app y ejecuta:

```powershell
powershell -ExecutionPolicy Bypass -File driver\windows-driver.ps1 -Uninstall
```

Desenchufa y vuelve a enchufar el adaptador. Windows volverá a usar su driver Realtek y la app dejará de poder usar el
adaptador hasta que instales el suyo otra vez.

## Pedir ayuda

Abre una [incidencia en GitHub](https://github.com/Pwn3dP4nd4/FPV-PitScope/issues) e incluye:

- la versión de la app (**Ayuda → Acerca de**) y del sistema operativo;
- el modelo, la versión y el ID USB del adaptador;
- el puerto USB que usas y si hay un hub o un alargador;
- qué hiciste, qué esperabas y qué pasó, con el mensaje exacto;
- el log (**Archivo → Abrir carpeta del log**).

Para guardar más detalles en el log, cierra la app, ábrela con `--verbose` y repite el problema.

> Las incidencias son **públicas**. Antes de adjuntar el log, ábrelo y borra los datos personales, como tu nombre de
> usuario en las rutas de las carpetas. No adjuntes vídeos ni grabaciones IQ de otras personas.
