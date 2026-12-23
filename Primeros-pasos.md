# Primeros pasos

*[English](Getting-started) · **Español***

De la descarga a ver el primer vídeo.

## 1. Qué necesitas

- Un PC con **Windows 10/11 de 64 bits** o **Linux x64**.
- Un adaptador WiFi USB con chip **RTL8812BU**:

  | Adaptador | ID USB |
  |---|---|
  | BrosTrend AC1200 (AC1L / AC3L / AC5L) y otros con el ID genérico | `0bda:b812` |
  | TP-Link Archer T4U **v3** | `2357:0115` |
  | TP-Link Archer T3U | `2357:012d` |
  | TP-Link Archer T3U Plus | `2357:0138` |
  | Linksys WUSB6300 **V2** | `13b1:0045` |

  Fíjate en la versión: el mismo nombre comercial puede llevar otro chip. Por ejemplo, el Linksys WUSB6300 **V1**
  (`13b1:003f`) lleva un RTL8812AU y **no vale**. Este proyecto se ha probado con un BrosTrend AC1200.
- Un **puerto USB 3**. Enchufa el adaptador directamente en un puerto USB 3 trasero de la placa base, sin hub ni
  alargador. Con USB 2 funciona más limitado. Si hay cortes, consulta
  [Solución de problemas](Solucion-de-problemas#la-imagen-se-corta-cada-pocos-segundos).
- Un **dron con VTX analógico** de 5,8 GHz. El VTX es el emisor de vídeo que va **en el dron**; el adaptador USB, en
  el PC, solo recibe. El vídeo **HDZero** también se puede ver; el de DJI y Walksnail, no.

> **¿Sin adaptador?** Una placa ESP32-C5 puede medir la banda de 5,8 GHz y mostrar una imagen analógica con poca
> resolución, en esta app o en el navegador: consulta [Placa ESP32-C5 y versión web](Placa-ESP32-C5-y-version-web).

> Mientras lo usa esta app, el adaptador no sirve para conectarse a Internet. En Windows tampoco servirá mientras
> tenga instalado el driver WinUSB.

## 2. Instalar en Windows

1. Descarga el `.zip` de Windows de la
   [última versión](https://github.com/Pwn3dP4nd4/FPV-PitScope/releases/latest) y **descomprímelo entero**.
   No abras la app desde dentro del zip.
2. Enchufa el adaptador y abre `FPV-PitScope.exe`. La primera vez es normal que diga que no puede abrir el
   adaptador: falta el driver.
3. Elige **Archivo → Instalar driver del adaptador (WinUSB)...** y acepta el permiso de administrador. Espera a que
   termine la ventana de PowerShell. Se queda abierta para que puedas leer el resultado.
4. Cierra la app, **desenchufa y vuelve a enchufar** el adaptador, y abre la app otra vez.

El driver se instala una sola vez: se mantiene al desenchufar el adaptador. Si cambias a otro modelo de adaptador,
vuelve a instalarlo desde la versión más reciente de la app.

- **No hace falta Zadig.** El instalador borra las copias del driver que haya dejado.
- **No instales UsbDk.** Impide que el adaptador pase a USB 3, aunque la app no lo use.
- **Qué cambia en el PC:** el instalador crea un certificado local para firmar el driver, borra su clave privada y
  añade el certificado a los almacenes de confianza del equipo. Para quitarlo, consulta
  [Desinstalar el driver](Solucion-de-problemas#desinstalar-el-driver-de-windows).

**Archivo → Crear acceso directo en el escritorio** crea un icono para abrir la app.

## 3. Instalar en Linux

1. Descarga el `.tar.gz` de Linux de la
   [última versión](https://github.com/Pwn3dP4nd4/FPV-PitScope/releases/latest) y descomprímelo. Usa Qt 6 (con
   Qt SerialPort), libusb y FFmpeg del sistema. Está compilado en Ubuntu 24.04; si en tu distribución no arranca,
   [compílalo](https://github.com/Pwn3dP4nd4/FPV-PitScope/blob/main/README.es.md#compilar).
2. Da permiso a tu usuario para usar el adaptador. Solo hace falta una vez, desde la carpeta descomprimida:

   ```bash
   sudo cp 60-kepyur.rules /etc/udev/rules.d/
   sudo udevadm control --reload && sudo udevadm trigger
   ```

3. Desenchufa y vuelve a enchufar el adaptador, y abre la app con `./FPV-PitScope`.

No hay que quitar el driver WiFi del sistema: se suelta solo cuando la app abre el adaptador.

## 4. El primer vídeo

1. Enciende el **dron**, con la antena de su VTX puesta.
2. Abre la app. El adaptador se conecta solo: el chip tarda unos segundos en arrancar (algo más si antes tiene que
   pasar de USB 2 a USB 3). Cuando está listo, abajo a la izquierda pone **Conectado**.
3. La primera vez, la app escanea toda la banda y, al terminar, muestra el piloto analógico con más señal. Las
   siguientes veces vuelve al último canal que viste.

![La sección Vídeo: los pilotos encontrados a la izquierda y la imagen a la derecha](img/video-es.png)

*Imagen del modo demo: las barras de colores ocupan el lugar del vídeo.*

Si no hay adaptador, aparece un **aviso rojo** en todas las secciones. Enchúfalo y pulsa **Conectar adaptador**:

![Aviso rojo de que no hay ningún adaptador conectado](img/no-adapter-es.png)

## 5. Las tres secciones

En la barra lateral, por este orden:

| Sección | Para qué sirve | Manual |
|---|---|---|
| *Analizar* → **Canales 5,8 GHz** | Elegir canales de vídeo y vigilar una carrera | [Elegir canales](Elegir-canales) · [Seguir una carrera](Seguir-una-carrera) |
| *Analizar* → **ELRS 2,4 GHz** | Medir la banda de 2,4 GHz y configurar ExpressLRS | [Analizar ELRS](Analizar-ELRS) |
| *Recibir* → **Vídeo** | Buscar pilotos, ver y grabar | [Ver y grabar vídeo](Ver-y-grabar-video) |

La flecha de arriba pliega la barra lateral. Puedes cambiar de sección sin parar un análisis; un punto verde marca la
que está midiendo. El adaptador solo hace **una cosa a la vez**: mientras mide un analizador no hay vídeo, y al
empezar un analizador se para el otro. **Ctrl+1**, **Ctrl+2** y **Ctrl+3** abren las tres secciones.

El idioma se cambia en el menú **Idioma** y el tema claro u oscuro, en **Ver → Tema**. El resto de opciones está en
[Ajustes y archivos](Ajustes-y-archivos).

## 6. Actualizaciones

Cuando sale una versión nueva, un aviso arriba de la ventana ofrece **Actualizar**: descarga la versión nueva, la
comprueba y reinicia la app, con una ventana pequeña que te dice cómo va. **Novedades** muestra lo que ha cambiado. Durante una carrera, el aviso espera a que
acabe. **Opciones → Buscar versiones nuevas** lo desactiva.

Solo se abre una copia de la app a la vez. Si la abres otra vez, pasa al frente la ventana que ya estaba abierta.

## Probar sin adaptador

El modo demo muestra vídeo, pilotos y análisis **simulados**. En Windows, abre PowerShell en la carpeta de la app:

```powershell
.\FPV-PitScope.exe --demo
```

En Linux: `./FPV-PitScope --demo`.

## Uso responsable

Recibe solo tus propios equipos, o los de otros pilotos con su permiso. Grabar o difundir el vídeo de otra persona sin
permiso puede vulnerar su intimidad o el secreto de las comunicaciones. Comprueba también qué frecuencias y potencias
se permiten donde vuelas.
