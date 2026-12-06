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
| Es tuyo y **se queda** en ese canal | **Fija** el canal. Saldrá como *(fijado)* |
| Es tuyo y **puede cambiar** | **Márcalo** en la lista. Su señal no contará como interferencia |
| No es tuyo | No lo marques |

Las marcas solo valen para el análisis en curso. Si hay otra persona en un canal que tienes fijado, la app la toma por
tu piloto: quita el fijado.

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

Debajo hay una marca por cada canal analógico y HDZero: **verde** (limpio), **amarillo** (algo de interferencia) o
**rojo** (ocupado o con ruido). Pasa el ratón por la gráfica para ver la frecuencia, el canal y los niveles medidos.

## La pestaña Recomendación

Debajo de la gráfica, la pestaña **Recomendación** lista los canales recomendados. Cada fila tiene, de izquierda a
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

## Mensajes habituales

- **No caben tantos pilotos...**: añade bandas, quita algún fijado o volad menos a la vez.
- **Incluso los mejores canales tienen interferencia apreciable aquí**: prueba en otro sitio o apaga las redes WiFi
  que sean tuyas.
- **encima de la red WiFi... (ahora callada, no cuando se use)**: el canal parece libre, pero dejará de estarlo cuando
  alguien use esa red.

Cuando tengas los canales repartidos, puedes [seguir la carrera](Seguir-una-carrera).
