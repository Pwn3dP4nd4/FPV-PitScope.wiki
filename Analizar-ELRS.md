# Analizar ELRS de 2,4 GHz

*[English](Analyze-ELRS) · **Español***

La sección **ELRS 2,4 GHz** mide lo ocupada que está la banda y sugiere cómo configurar ExpressLRS. No busca un canal
libre, porque ELRS salta por sus 80 canales y no se puede quitar ninguno. No sirve para ELRS de 900 MHz.

![El analizador de ELRS en modo demo, con mucha interferencia y los ajustes sugeridos](img/elrs-es.png)

*Datos simulados del modo demo.*

## Paso a paso

1. **Pon el adaptador en la zona de vuelo.** Mide lo que llega a ese punto, no lo que recibe el dron en el aire.
2. **Apaga tu emisora y tu receptor.** Tu propio enlace no es interferencia, pero puede tapar otras señales.
3. Rellena los ajustes:
   - **Vuelo**: *Carreras*, *Freestyle* o *Largo alcance*.
   - **Dominio regulatorio de ELRS**: el de tu firmware. Elige *ISM 2,4 GHz* si pone `ISM2G4` o *UE LBT* si pone
     `CE_LBT`. Cambiarlo aquí no cambia tu firmware.
   - **Otros pilotos ELRS**: los que volarán a la vez con ELRS de 2,4 GHz, **sin contarte a ti**.
4. Pulsa **Empezar el análisis**.
5. Deja marcada **Parar cuando el resultado no cambie**. El análisis durará al menos 30 s y parará cuando el resultado
   lleve 15 s estable y la media esté completa. Como mucho, durará 2 minutos. También puedes pulsar **Parar**.
6. Mira primero el **veredicto** y luego los ajustes para la emisora.

## El veredicto

**Banda limpia**, **Algo de interferencia** o **Mucha interferencia**. Debajo indica cuántos canales están limpios u
ocupados y qué parte de los saltos cae en un momento ocupado. El veredicto también tiene en cuenta los **Otros pilotos
ELRS** que hayas indicado. **Aún midiendo** significa que todavía faltan datos.

Un salto que cae en un momento ocupado no siempre es un paquete perdido. Es una estimación para comparar sitios y
modos, no una garantía del enlace.

## Pasar los ajustes a la emisora

La tarjeta **En el script Lua de ExpressLRS de tu emisora** usa los nombres del menú de ELRS:

| Ajuste | Qué tener en cuenta |
|---|---|
| **Packet Rate** | Si tu emisora no muestra el modo sugerido, elige otro de la tabla de **Por qué y más consejos** |
| **Telem Ratio** | *Race* apaga la telemetría con el dron armado. En los demás casos se sugiere *Std* |
| **Antenna Mode** | Solo aparece si *Gemini* puede ayudar. Necesita un módulo TX Gemini y un receptor *true diversity*; si el receptor no lo es, usa *Switch* |
| **TX Power > Max Power** | Es un punto de partida de esta app, no una recomendación de ELRS. **No pases nunca de tu límite legal** |
| **TX Power > Dynamic** | *Dyn* adapta la potencia al enlace. Necesita telemetría |

Los nombres corresponden a los módulos SX1280 con ELRS 3.5.3 y 4.1.0, y se han comprobado en el código de ELRS, no en
una emisora. Otros módulos y versiones pueden tener otros. En los LR1121, por ejemplo, D250 y D500 se llaman DK250 y
DK500.

> ⚠️ **Cambia los ajustes en tierra y con el dron desarmado, nunca en vuelo.** Al cambiar *Packet Rate* se corta el
> enlace. Si vienes de una tasa *Full*, apaga antes el receptor, porque también cambia *Switch Mode*. Antes de volar,
> comprueba los mandos, los modos, el failsafe y el alcance.

## Qué hay en el aire

| Señal | Qué puede ser | Qué hacer |
|---|---|---|
| **Canal WiFi** con tráfico | Un router, un móvil, unas gafas o un DVR en uso | Si es tuyo, apaga su WiFi de 2,4 GHz o pásalo a 5 GHz. Si no, aléjate |
| **Canal WiFi**, solo beacons | Una red encendida, pero sin uso ahora | Tenla en cuenta: puede empezar a usarse |
| **Señales que saltan** | Bluetooth, otras emisoras o el ELRS de otros pilotos | Apaga las que no se usen. Cada piloto debe tener su propia frase de enlace |
| **Señal continua** | Un vídeo de 2,4 GHz, una cámara inalámbrica o un vigilabebés | Busca el origen y apágalo, o aléjate |
| **Señal muy fuerte cerca** | Algo emite muy cerca del adaptador | Aleja el adaptador o la fuente y vuelve a medir |

Acuérdate también de la **WiFi del propio ELRS** en el módulo TX, el backpack y el receptor. El receptor la enciende
solo si pasa un rato sin enlace (60 s con las opciones por defecto). Para evitarlo, enciende primero la emisora. No
dejes ninguno en modo WiFi mientras vuelas.

## Leer la gráfica

La zona azul es el **nivel medio**, la línea naranja marca los **picos** y el fondo marrón, las **ráfagas**. Debajo
están los 80 canales de ELRS: **verde** (limpio), **amarillo** (ocupado a ratos), **rojo** (ocupado a menudo) o
**gris** (sin medir). Pasa el ratón por la gráfica para ver la frecuencia, el canal y los niveles.

Los dos primeros canales siempre salen en gris: el adaptador no llega por debajo de 2402 MHz. Cerca de los bordes de
la banda, las señales salen unos dB más débiles.

**Media** indica cuántos barridos se promedian. Con menos, los cambios se notan antes. Con más, es más fácil captar
redes WiFi que transmiten a ratos.

## Por qué y más consejos

Este apartado explica las sugerencias y compara los modos con una **estimación de los paquetes perdidos**. Si has
indicado otros pilotos, el cálculo supone que todos usan el mismo modo. Es un máximo: cuando coinciden dos paquetes,
el más fuerte suele llegar igual.

Para más información sobre los ajustes, consulta la [documentación de ExpressLRS](https://www.expresslrs.org/).
