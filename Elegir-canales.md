# Elegir canales de 5,8 GHz

*[English](Choose-channels) · **Español***

Cómo repartir canales entre varios pilotos con la sección **Canales 5,8 GHz**. Para saber cómo se calcula la
recomendación, consulta [Analizador de 5,8 GHz](Analizador-de-canales).

![El analizador de 5,8 GHz en modo demo, con cuatro canales recomendados](img/channels-es.png)

*Datos simulados del modo demo.*

## Paso a paso

1. **Pon el adaptador donde vais a recibir el vídeo.** El analizador solo mide lo que llega a ese punto.
2. **Apaga los VTX del grupo** (los emisores de vídeo de los drones). Si alguno tiene que seguir encendido, consulta
   [Pilotos en el aire](#pilotos-en-el-aire).
3. **Marca las bandas** que admiten todos los VTX. Con el **▾** de cada banda puedes quitar canales sueltos. Quitar
   los canales de los extremos acorta el barrido. La banda L está desmarcada por defecto.
4. **Indica cuántos pilotos vuelan a la vez**, separando analógicos y HDZero. Marca **HDZero en modo estrecho** solo
   si todos los HDZero lo usan.
5. **Elige las Reglas WiFi** de donde vuelas: *Europa* o *EE. UU. y otros*. Solo sirven para saber qué canales puede
   usar una red WiFi. No comprueban qué canales de vídeo son legales.
6. Pulsa **Empezar el análisis** y espera **al menos un minuto**. Una red WiFi sin tráfico puede no verse en los
   primeros barridos.
7. Reparte los canales de **Recomendados** y pulsa **Parar**.

> **Legalidad:** la app elige entre las bandas que marques, pero no sabe cuáles están permitidas donde vuelas.
> Compruébalo antes; hay más información en [Normativa](Analizador-de-canales#normativa).

## Pilotos en el aire

La lista **En el aire** muestra los VTX detectados. Sin fijar ni marcar, cada uno cuenta como ocupado por otra
persona.

| Situación | Qué hacer |
|---|---|
| Es tuyo y **se queda** en ese canal | **Fija** el canal. Saldrá con una chincheta |
| Es tuyo y **puede cambiar** | **Márcalo** en la lista. Su señal no contará como interferencia |
| No es tuyo | No lo marques |

Las marcas solo valen para el análisis en curso. Si hay otra persona en un canal que tienes fijado, la app la toma por
tu piloto: quita el fijado.

Tus pilotos y tus canales fijados siguen en la lista aunque no se vean: con un **punto verde** si están en el aire y
con un **círculo gris** si no (al dejar el ratón encima, dice desde hace cuánto). El botón **+** añade uno de tus
pilotos antes de verlo, por banda y canal; desmárcalo para quitarlo de la lista. Con tu canal fijado, perder la imagen
un rato o una lectura floja no hacen que tu canal parezca ocupado ni se inventan redes WiFi a su lado.

Un piloto a más de 3 MHz de su canal lleva un **termómetro**: puede estar en un canal cercano, o su VTX puede estar
desviándose porque se ha calentado demasiado.

Debajo de la lista, **Recordar** indica cuántos barridos se promedian. Con menos, los cambios se notan antes. Con más,
el resultado es más estable.

## Leer la gráfica

| Lo que se ve | Qué significa |
|---|---|
| Zona azul sobre el eje | Nivel medio sobre el ruido: lo que está casi siempre |
| Línea naranja | La ráfaga más fuerte reciente: lo que aparece a ratos |
| Fondo marrón | Interferencia a ráfagas, típica del WiFi |
| Franja vertical azul o morada | Canal recomendado, analógico o HDZero |
| Línea vertical discontinua roja | Piloto en el aire que no se ha dado por tuyo |
| **WiFi 165** | Red WiFi vista. La parte discontinua es lo que podría llegar a ocupar |
| Barra **Barrido** | Lo brillante se acaba de medir |
| Línea discontinua | **Retener máximos**: el nivel más alto visto en cada frecuencia |
| Zona rayada y termómetro | Un VTX fuera de su canal, desde el canal hasta donde está |

Debajo hay una marca por cada canal analógico y HDZero: **verde** (limpio), **amarillo** (algo de interferencia) o
**rojo** (ocupado o con ruido). Pasa el ratón por la gráfica para ver la frecuencia, el canal y los niveles medidos.
Con **Ver → Colores para daltónicos** son azul, amarillo y rojo, y las marcas también cambian de forma.

Los botones de la línea de encima de la gráfica:

- **Leyenda** explica sobre la gráfica cada color y cada marca. La cascada tiene la suya.
- **Retener máximos** guarda el nivel más alto visto en cada frecuencia, para pillar las señales que van y vienen.
  Empieza de cero al encenderlo o al empezar el análisis.
- **Exportar...** guarda el espectro en CSV (una fila por frecuencia, en dB sobre el suelo de ruido) o como imagen
  PNG. También sirve para [compartir la medición](#compartir-una-medición).

**Limpiar**, junto al botón del análisis, borra las gráficas y la media y vuelve a barrer desde cero sin parar, para
ver la banda tal como está ahora. En carrera está desactivado.

Bajo la gráfica, la **cascada** (se puede plegar) guarda una fila por barrido, la más reciente arriba: unos 3 minutos
con toda la banda. Una franja continua es un VTX; puntos sueltos, WiFi. Se ve cuándo se encendió un VTX y si se
desplaza al calentarse.

### Compartir una medición

Las mediciones con otros VTX y receptores nos ayudan a mejorar el analizador. Si la app acierta, también nos sirve
saberlo.

1. Enciende el VTX y fija su canal.
2. Empieza el análisis y espera al menos 5 barridos.
3. Elige **Exportar... → Compartir medición...** y uno de los dos botones:
   - **Publicar en GitHub...** guarda el archivo, abre su carpeta y te abre un
     [formulario](https://github.com/Pwn3dP4nd4/FPV-PitScope/issues/new?template=measurement.yml) con el receptor y los canales
     fijados ya puestos. Arrastra ahí el archivo y completa el resto: solo tú sabes qué VTX era, con qué potencia y si
     la app acertó.
   - **Guardar informe...** solo guarda el archivo, donde tú elijas. La app recuerda la carpeta.

El archivo lleva el espectro, el receptor, la versión de la app, tu sistema operativo y lo que la app ha detectado y
recomendado. **No lleva nombres de pilotos ni de redes WiFi**. Para publicarlo necesitas una cuenta de GitHub, lo que
mandas es público y no se publica nada hasta que envías el formulario.

## La pestaña Canales

Debajo de la gráfica, la pestaña **Canales** lista los canales recomendados. Cada fila tiene, de izquierda a
derecha:

- **Fijar**: márcala en un canal ya repartido (más abajo).
- **Sistema**, **Canal** y **MHz**.
- **Interferencia**: el nivel medio en todo el canal. Cuanto más bajo, mejor.
- **Ráfagas**: la parte del tiempo en que le llegan señales intermitentes. Cuanto más cerca del 0 %, mejor.
- **Notas**: otros problemas, como una red WiFi cerca o un piloto demasiado próximo.

### Fijar canales ya repartidos

Si alguien no puede cambiar de canal, **fíjalo** y la app buscará canales compatibles para los demás:

- marca **Fijar** en su fila de la tabla, o
- haz **clic derecho en la marca del canal** en la gráfica. Así puedes fijar cualquier canal, aunque no esté
  recomendado.

Los canales fijados cuentan dentro del total: con 4 pilotos y 2 fijados, la app busca otros 2. Se guardan al cerrar.
Antes de otra sesión, revísalos o pulsa **Quitar todos los fijados**.

Si voláis siempre los mismos, guardaos como una [manga](Seguir-una-carrera#pilotos-y-mangas): al elegirla arriba se
fija el canal de cada uno, con su nombre. La pestaña pone entonces primero a sus pilotos y, aparte, canales para más
pilotos.

## Mensajes habituales

- **No caben tantos pilotos...**: añade bandas, quita algún fijado o volad menos a la vez.
- **Incluso los mejores canales tienen interferencia apreciable aquí**: prueba en otro sitio o apaga las redes WiFi
  que sean tuyas.
- **encima de la red WiFi... (ahora callada, no cuando se use)**: el canal parece libre, pero dejará de estarlo cuando
  alguien use esa red.
- **El suelo de ruido ha subido... dB desde el principio**: una emisora a mucha potencia junto al adaptador (ELRS,
  Crossfire) lo satura, aunque no emita en 5,8 GHz. Aléjala o bájale la potencia: mientras tanto, todos los canales se
  ven más ruidosos.
- **Señal muy fuerte cerca de... MHz: el adaptador ha bajado ahí su ganancia**: seguramente un VTX pegado al
  adaptador. Las señales flojas de alrededor pueden no verse.

Cuando tengas los canales repartidos, puedes [seguir la carrera](Seguir-una-carrera).
