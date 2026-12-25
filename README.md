# StepWeave on BrickLayers

[![Version: v0.2.1\_SW0.1.5](https://img.shields.io/badge/Version-v0.2.1_SW0.1.5-blue?style=for-the-badge\&logo=v "Version: v0.2.1_SW0.1.5")]()

**StepWeave on BrickLayers** es un script de post-procesado de G-code para OrcaSlicer, PrusaSlicer y Bambu Studio que combina la técnica *Brick Layers* con un entrelazado alternado de las superficies sólidas (*StepWeave*), mejorando la resistencia de las piezas tanto en los bordes como en los fondos y tapas.

* **BrickLayers**: Script de Post-Proceso de paredes entrelazadas para PrusaSlicer, OrcaSlicer y BambuStudio

- **StepWeave**: Técnica de entrelazado del relleno sólido a nivel micrométrico.

![StepWeave](./img/Captura_StepWeave-3.png)

### Información

* **Versión actual del script:** `v0.2.1-WS0.1.5`\
  (`BrickLayers v0.2.1 + StepWeave 0.1.5`)
* **Repositorio base:** [StepWeave-on-BrickLayers](https://github.com/RafaelReyesCarmona/StepWeave-on-BrickLayers)
* **Proyecto original:** [BrickLayers de Geek Detour](https://github.com/GeekDetour/BrickLayers)

Este repositorio es un fork de **BrickLayers** de Geek Detour, al que se ha añadido una nueva técnica para conseguir propiedades mecánicas similares en superficies sólidas, no solo en los bordes. [github](https://github.com/RafaelReyesCarmona/StepWeave-on-BrickLayers)

## Qué hace

### Brick Layers

*Brick Layers* desplaza selectivamente parte de los perímetros internos a la capa siguiente, creando un patrón de mampostería entre capas. Esto aumenta la resistencia de la pieza frente a esfuerzos de flexión y cizalla, ya que las capas quedan entrelazadas en lugar de apilarse de forma continua.

<p align0center>
<img src="./img/bricklayers.png" width=100>
</p>

### StepWeave

*StepWeave* extiende esa idea a las superficies sólidas.

El método **StepWeave** debe su nombre a la combinación de "Step" (por el salto vertical en el eje Z entre líneas de extrusión adyacentes) y "Weave" (por el entramado tridimensional
que se genera al entrecruzar capas monotónicas). Esta técnica se basa en alterar la altura del eje Z durante el recorrido de relleno monotónico (por ejemplo, alternando líneas a una
altura base Z y líneas a Z + offset, como 0.08 mm). Al imprimir la siguiente capa rotada (a 90º o en ángulos alternos), las crestas y valles se cruzan formando una micromalla o
estructura tridimensional tipo "gofre" (waffle).

En resumen, se aplica en:

* En superficies de relleno sólido inferior (*bottom / floor*), alternando la altura Z de las líneas de relleno consecutivas.
* Opcionalmente, puede hacer lo mismo en las últimas capas de la superficie superior (*top / ceiling*).
* El desplazamiento vertical se calcula a partir de la altura de capa y del diámetro de boquilla, con límites de seguridad para evitar una separación excesiva entre líneas.

El resultado es una superficie con un pequeño relieve alternado que mejora la adhesión entre capas y la resistencia de fondos y tapas, de forma análoga a como *Brick Layers* mejora los perímetros.


  | StepWeave entre capas sólidas  | StepWeave siguiente capa |
  | :---: | :---: |
  | <img src="./img/Captura_StepWeave-1.png" alt="Benchy: StepWeave imprimiendo una capa de relleno sólido." width=400> | <img src="./img/Captura_StepWeave-2.png" alt="Benchy: StepWeave imprimiendo la siguiente capa de relleno sólido." width=400> |

## Revolución Mecánica y Estructural en FDM

En la impresión 3D FDM tradicional, las capas se depositan sobre planos completamente lisos, lo que convierte la delaminación en el principal fallo de este método de fabricación aditiva.
**StepWeave** revoluciona este proceso aportando:

* **Enclavamiento Mecánico (Mechanical Interlooking)**: Las crespas de una capa encajan en los valles de la capa adyacente perpendicular, creando puntos de anclaje bidireccionales que
  bloquean el deslizamiento por cizalladura.
* **Aumento del Área de Contacto Real y Fusión Térmica**: La topografía ondulada incrementa la superficie de contacto entre capas, permitiendo que el plástico fluya en los micro-valles
  y mejore la soldadura térmica inter-capa.
* **Isometría Mecánica**: Al cruzar las ondas y mantener el relleno monotónico, se elimina la dirección preferente de rotura, homogeneizando la rigidez en las tres direcciones.
* **Versatilidad de Aplicación**: Puede aplicarse exclusivamente en capas internas e intermedias, realizando la capa final liso (sin offset Z) para mantener el acabado estético
  convencional mientras se multiplica la resistencia interna. Si se aplica en la capa superior, produce acabados funcionales (textura de agarre, hidrofobicidad Cassie-Baxter,
  retención de lubricantes y acabado mate satinado por difracción de la luz)

### Comparativa con otras Técnicas de Adhesión Inter-Capa

| Categoría          | Técnicas Existentes en la Industria                                                                                           | Método StepWeave                                                                                                                                          |
| :----------------- | :---------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Química / Aditivos | Uso de promotores multihidracida, nanoláminas Janus, enlaces covalentes dinámicos o fotoiniciadores para curado UV posterior. | 100% Mecánico y Algorítmico: No requiere modificar la química del polímero ni usar filamentos especiales.                                                 |
| Hardware Complejo  | Inserción de remaches transversales, boquillas con protuberancias de texturizado o ranurado asistido por láser.               | Compatible con FDM Estándar: Se ejecuta únicamente mediante ingeniería de código G-code y trayectorias de laminado (slicing), sin modificar la impresora. |
| Post-procesado     | Suavizado por vapor químico (Vapor Smoothing).                                                                                | Refuerzo Estructural Integrado: Actúa durante el proceso de impresión sobre la matriz interna y no solo en la capa externa.                               |

## Infografía:

***

<p align0center><img src="img/Refuerzo_estructural_en_impresi%C3%B3n_3D.png" width=900></p>

***

# Sobre esta versión: BrickLayer v0.2.1 + StepWeave 0.1.5 (La Combinación Perfecta)

La técnica **BrickLayers** (o paredes entrelazadas) altera la altura Z de los perímetros de forma alterada y escalonada (como el trabado de los ladrillos
de una pared), con lo que se evita planos de ruptura en las paredes y bordes de las piezas impresas en FDM.

El uso conjunto de **StepWeave** y **BrickLayers** constituye el sistema de refuerzo definitivo para la fabricación aditiva:

* **BrickLayers** resuelve el enclavamiento y la continuidad a **escala macro** en las fronteras de los perímetros y bordes de la pieza.
* **StepWeave** genera una micro-malla tridimensional a escala **micro** a lo largo de todas las capas de relleno sólido interno.

Al combinar ambas soluciones, se eliminan por completo los planos débiles de fallo en los ejes X, Y y Z. Esta sinergia
transforma piezas FDM típicamente anisotrópicas en estructuras sólidas, isotrópicas y altamente resistentes

## Requisitos

* **Python 3.8 o superior** recomendado.
* No requiere librerías externas: el script usa solo la librería estándar de Python.
* OrcaSlicer, PrusaSlicer o Bambu Studio configurados para ejecutar scripts de post-procesado.

## Instalación en OrcaSlicer

### 1. Descargar el script

Descarga el archivo:
```text
stepweave_bricklayers.py
```

Guárdalo en una carpeta estable, por ejemplo:
```text
C:\Users\TuUsuario\Documents\StepWeave\stepweave_bricklayers.py
```

Evita carpetas temporales o rutas que puedan cambiar, ya que OrcaSlicer ejecutará el script desde esa ruta.

### 2. Configurar el post-procesado

Edita la sección de **Scripts de post-procesado** (*Post-processing scripts*), en el apartado **Otros** (*Others*).

![Script_Post-proceso](./img/Captura_post-proceso.png)

Ten en cuenta **las rutas** de:

* La carpeta de **instalacion de Python**.
* La carpeta donde  **guardaste `stepweave_bricklayers.py`**.

OrcaSlicer ejecutará el script automáticamente después de generar el G-code.

### **Windows🖥️**
---
* Normal Python (CPython):
>[!TIP]
>  "C:\Archivos de programa\Python\Python313\python.exe" "C:\Users\TuUsuario\Documents\StepWeave\stepweave_bricklayers.py" -startAtLayer 3 -extrusionMultiplier 1.05 -enabled 1 -enableFloor 1 -nozzleDiameter 0.4 -protectBridges 1;
* PYPY3:
>[!TIP]
>  "C:\3DPrinting\pypy3.11-v7.3.19-win64\pypy3.exe" "C:\Users\TuUsuario\Documents\StepWeave\stepweave_bricklayers.py" -startAtLayer 3 -extrusionMultiplier 1.05 -enabled 1 -enableFloor 1 -nozzleDiameter 0.4 -protectBridges 1;
---

### **Mac/Linux 🍏 🐧**
---
* CPython (installed globally):
>[!TIP]
>  /usr/local/bin/python3 /Volumes/3DPrinting/Scripts/stepweave_bricklayers.py -startAtLayer 3 -extrusionMultiplier 1.05 -enabled 1 -enableFloor 1 -nozzleDiameter 0.4 -protectBridges 1;
* CPython (installed locally):
>[!TIP]
>  /Users/YourName/.pyenv/shims/python3 /Volumes/3DPrinting/Scripts/stepweave_bricklayers.py -startAtLayer 3 -extrusionMultiplier 1.05 -enabled 1 -enableFloor 1 -nozzleDiameter 0.4 -protectBridges 1;
* PyPy3 (installed globally):
>[!TIP]
>  /usr/local/bin/pypy3 /Volumes/3DPrinting/Scripts/stepweave_bricklayers.py -startAtLayer 3 -extrusionMultiplier 1.05 -enabled 1 -enableFloor 1 -nozzleDiameter 0.4 -protectBridges 1;
* PyPy3 (installed locally):
>[!TIP]
>  /Users/YourName/.pyenv/versions/pypy3/bin/pypy3 /Volumes/3DPrinting/Scripts/stepweave_bricklayers.py -startAtLayer 3 -extrusionMultiplier 1.05 -enabled 1 -enableFloor 1 -nozzleDiameter 0.4 -protectBridges 1;
---

### Opciones adicionales

Para que StepWeave pueda realizar el alternado de alturas de capa y crear la malla micrométrica, necesita que el patrón de relleno de las capas sólidas sea `Línea Monotónica`. Las pruebas que se han realizado para ver el comportamiento de StepWeave se ha utilizado las opciones:

  | Configuración Fuerza 1  | Configuración Fuerza 2 |
  | :---: | :---: |
  | <img src="./img/Captura_configuracion-fuerza-1.png" alt="Configuración 1" width=400> | <img src="./img/Captura_configuracion-fuerza-2.png" alt="Configuración 2" width=400> |


### 3. Verificar la instalación

Lamina una pieza pequeña y comprueba que el G-code generado contiene comentarios del script, por ejemplo:

```text
; BRICK: Surface Travel
; BRICK: Travel
; BRICK: Z-Hop Up
```

Si aparecen esos comentarios, el script se está ejecutando correctamente. (`Surface Travel` solo aparece si hay superficies StepWeave). La lista completa está en [Comentarios `BRICK:` del G-code](#comentarios-brick-del-g-code). Tambien puedes ver el resultado en el visor de OrcaSlicer, verás líneas entrelazadas a diferentes alturas. Si no puedes ver el resultado puedes utilizar *`BrickLayers-Web`* que genera una vista previa del laminado con BrickLayers (este proyecto no tiene StepWeave incluido).


## Uso básico

Con la configuración por defecto, basta con laminar normalmente. El script aplicará:

* *Brick Layers* a partir de la capa 3.
* Entrelazado de superficies sólidas inferiores.
* Multiplicador de extrusión global del 5%.
* Correcciones de travels y retracciones necesarias para mantener la coherencia del G-code.
* Protección de puentes: se imprimen después de los perímetros desplazados, sin omitir la capa.

### Parámetros por defecto:

| Parámetro              | Valor recomendado | Descripción                                     |
| ---------------------- | ----------------- | ----------------------------------------------- |
| `-startAtLayer`        | `3`               | Capa desde la que se aplica Brick Layers        |
| `-extrusionMultiplier` | `1.05`            | Multiplicador global de extrusión               |
| `-enableFloor`         | `1`               | Activa el entrelazado de superficies inferiores |
| `-enableFloorTopLayer` | `0`               | Desactivado por defecto                         |
| `-nozzleDiameter`      | `0.4`             | Diámetro de boquilla en mm                      |
| `-protectBridges`      | `1`               | Mantiene los puentes en su capa. Protección de puentes| 

## Opciones de línea de comandos

El script acepta los siguientes argumentos. Los nombres de las opciones no distinguen entre mayúsculas y minúsculas.

| Opción                 | Valor por defecto | Descripción                                                           |
| ---------------------- | ----------------- | --------------------------------------------------------------------- |
| `-inputFile`           | Obligatorio       | Archivo G-code de entrada                                             |
| `-outputFile`          | Ninguno           | Archivo G-code de salida; si no se indica, se sobrescribe el original |
| `-outputFilePostfix`   | Ninguno           | Añade un sufijo al nombre del archivo de salida                       |
| `-outputFolder`        | Ninguno           | Carpeta donde guardar el G-code modificado                            |
| `-enabled`             | `1`               | `0` desactiva el procesado, `1` lo activa                             |
| `-extrusionMultiplier` | `1.05`            | Multiplicador global de extrusión                                     |
| `-startAtLayer`        | `3`               | Primera capa a partir de la cual se aplica Brick Layers               |
| `-ignoreLayers`        | Ninguno           | Lista de capas individuales a ignorar                                 |
| `-ignoreLayersFromTo`  | Ninguno           | Rangos de capas a ignorar                                             |
| `-detectBridgeLayers`  | `0`               | Detecta capas con puentes y las omite de Brick Layers. Solo tiene efecto con `-protectBridges 0` |
| `-protectBridges`      | `1`               | Mantiene los puentes en su capa y los imprime después de los perímetros desplazados. Al activarlo se desactiva `-detectBridgeLayers` |
| `-enableFloor`         | `1`               | Activa el entrelazado de superficies inferiores                       |
| `-enableFloorTopLayer` | `0`               | Activa el entrelazado de la última capa superior                      |
| `-nozzleDiameter`      | `0.4`             | Diámetro de boquilla usado para calcular el desplazamiento seguro     |
| `-verbosity`           | `2`               | Nivel de salida por consola: `0`, `1`, `2` o `3`                      |
| `-noHeader`            | Desactivado       | Evita añadir la cabecera de BrickLayers al G-code                     |
| `-noLogging`           | Desactivado       | Desactiva el registro en archivo                                      |
| `-h`, `--help`         | —                 | Muestra la ayuda                                                      |
| `-v`, `--version`      | —                 | Muestra la versión del script                                         |

### Ejemplos

Ejecución básica:
```bash
python stepweave_bricklayers.py modelo.gcode
```

Guardar el resultado en otro archivo:
```bash
python stepweave_bricklayers.py modelo.gcode -outputFile modelo_stepweave.gcode
```

Guardar con sufijo:
```bash
python stepweave_bricklayers.py modelo.gcode -outputFilePostfix
```
Esto genera el archivo con el nombre: **"modelo_brick.gcode"**. Si escribes un texto despues de `-outputFilePostfix`, `_brick` se sustituye por este. (`-outputFilePostfix _StepWeave` -> **"modelo_StepWeave.gcode"**)

Guardar en una carpeta concreta:
```bash
python stepweave_bricklayers.py modelo.gcode -outputFolder .modified
```

Desactivar el entrelazado de superficies:
```bash
python stepweave_bricklayers.py modelo.gcode -enableFloor 0
```

Desactivar la protección de puentes (con `-protectBridges 0`, `-detectBridgeLayers` queda en su valor por defecto, `0`):
```bash
python stepweave_bricklayers.py modelo.gcode -protectBridges 0
```

Omitir Brick Layers en las capas con puentes (modo anterior):
```bash
python stepweave_bricklayers.py modelo.gcode -protectBridges 0 -detectBridgeLayers 1
```

Ignorar capas concretas:
```bash
python stepweave_bricklayers.py modelo.gcode -ignoreLayers 10 15 21
```

Ignorar rangos de capas:
```bash
python stepweave_bricklayers.py modelo.gcode -ignoreLayersFromTo 1 10 40 43
```

Comando de ayuda: 
```bash 
python stepweave_bricklayers.py -h
```
>Texto de ayuda en consola:
```text
usage: stepweave_bricklayers.py [-h] [-v] [-outputFile OUTPUTFILE] [-outputFilePostfix [OUTPUTFILEPOSTFIX]]
                                [-outputFolder OUTPUTFOLDER] [-extrusionMultiplier EXTRUSIONMULTIPLIER]
                                [-startAtLayer STARTATLAYER] [-ignoreLayers [IGNORELAYERS ...]]
                                [-ignoreLayersFromTo [IGNORELAYERSFROMTO ...]] [-detectBridgeLayers {0,1}]
                                [-protectBridges {0,1}] [-enableFloor {0,1}] [-enableFloorTopLayer {0,1}]
                                [-nozzleDiameter NOZZLEDIAMETER] [-enabled {0,1}] [-verbosity {0,1,2,3}] [-noHeader]
                                [-noLogging]
                                input_file

BrickLayers by Geek Detour + StepWeave by recaf  (v0.2.1-WS0.1.5)
Post-process GCode for Slicers.
https://github.com/RafaelReyesCarmona/StepWeave-on-BrickLayers/

Argument names are case-insensitive, so:
- outputFile, -OUTPUTFILE, and -outputfile all work.

positional arguments:
  input_file
                        Path to the input G-code file


options:
  -h, --help            Show this help message and exit.

  -v, --version         show program's version number and exit
  -outputFile OUTPUTFILE

                        Path to create a separate modified G-code file
                        Useful for converting files already on disk

                        If not specified, the input file content is overwritten
                        (which is how it works with a Slicer; it uses only the input_file)

  -outputFilePostfix [OUTPUTFILEPOSTFIX]

                        If -outputFile is not provided, the original filename is used with an appended suffix.
                        '_brick' is the default if used without a value

                        Example:
                        python bricklayers.py 3dbenchy.gcode -outputFilePostfix
                         -> Saves as '3dbenchy_brick.gcode'

  -outputFolder OUTPUTFOLDER

                        Specify a folder to save the modified G-code file.
                        If used with -outputFile, this option is ignored.
                        If used with -outputFilePostfix, the new filename is placed inside this folder.
                        If used alone, the original filename is used but saved in this folder.

                        Example:
                        python bricklayers.py 3dbenchy.gcode -outputFolder ./modified
                         -> Saves as './modified/3dbenchy.gcode'

                        python bricklayers.py 3dbenchy.gcode -outputFolder ./modified -outputFilePostfix
                         -> Saves as './modified/3dbenchy_brick.gcode'

  -extrusionMultiplier EXTRUSIONMULTIPLIER

                        Extrusion multiplier for first layer
                        Default: 1.05x

  -startAtLayer STARTATLAYER

                        Preserves the first layers
                        (default: 3). Set to 1 to start from the very first layer

  -ignoreLayers [IGNORELAYERS ...]

                        List of individual layers to ignore.
                        Example:
                        -ignoreLayers 10 15 21

  -ignoreLayersFromTo [IGNORELAYERSFROMTO ...]

                        Pairs of 'start' and 'end' layers to ignore.
                        Examples:
                        -ignoreLayersFromTo 1 10 40 43
                         ignores layers 1 to 10 and also from 40 to 43

                        -ignoreLayersFromTo 1 5 10
                         generates an error

  -detectBridgeLayers {0,1}

                        Enable skip BrickLayers on layers containing bridges.
                        Options:
                        0: Disable (default)
                        1: Enable 

  -protectBridges {0,1}

                        Enable keep bridges in their layer but print them after the displaced perimeters.
                        Enabling this option disables -detectBridgeLayers
                        Options:
                        0: Disable 
                        1: Enable (default)

  -enableFloor {0,1}
                        Enable interleaved bottom/floor solid surfaces. (StepWeave)
                        Options:
                        0: Disable
                        1: Enable (default)

  -enableFloorTopLayer {0,1}

                        Enable interleaved top/ceiling solid surfaces.
                        Only the final top surface layers are affected.
                        Requires -enableFloor 1.
                        Options:
                        0: Disable (default)
                        1: Enable

  -nozzleDiameter NOZZLEDIAMETER

                        Nozzle diameter in mm.
                        Used to calculate the safe vertical offset for
                        interleaved floor and ceiling surfaces.
                        Default: 0.4

  -enabled {0,1}
                        Enable BrickLayers
                        Options:
                        0: Disable
                        1: Enable (default)

  -verbosity {0,1,2,3}
                        Options:
                        0: No Output
                        1: Just Filenames
                        2: Progress (default)
                        3: Progress all lines, a bit slower

  -noHeader
                        Skip adding BrickLayers header to your G-code
                        Recommended only for automation
                        (header is helpful for debugging)

  -noLogging
                        Disables any Logging from BrickLayers
                        (NOT FULLY IMPLEMENTED YET)
```

## Cómo funciona internamente

El script procesa el G-code línea a línea y mantiene un simulador de estado que registra:

* Posición X, Y y Z.
* Posición del extrusor.
* Velocidad de avance.
* Modo de posicionamiento absoluto o relativo.
* Modo de extrusión absoluto o relativo.
* Estado de retracción y extrusión.
* Detección de cambios de capa y de tipo de feature.

A partir de esa información, el script:

1. Identifica los perímetros internos candidatos para ser desplazados.
2. Agrupa los bucles concéntricos y no concéntricos.
3. Difiere selectivamente parte de los perímetros internos a la capa siguiente.
4. Recalcula la extrusión de las líneas movidas.
5. Retiene los puentes (`-protectBridges 1`) y los escribe después de los perímetros desplazados.
6. Detecta superficies sólidas elegibles y asigna a sus líneas la altura alternada de StepWeave.
7. Conecta todas las extrusiones en un paso final (`stitch`), que escribe los travels, las retracciones y los cambios de Z.

### Cómo se generan los travels

Los pasos anteriores solo deciden qué se extruye, en qué orden y a qué altura. El paso `stitch` retiene todo lo que hay entre dos extrusiones hasta conocer la siguiente, y entonces:

* Si las dos extrusiones también eran consecutivas en el G-code original, conserva sus movimientos originales (y añade el cambio de Z de StepWeave si hace falta).
* Si no lo eran, descarta esos movimientos y escribe un único travel directo. A partir de 1,5 mm lleva retracción, wipe y Z-hop. Los comentarios y los comandos se conservan.
* Si entre ambas hay comandos que detienen o aparcan la impresora (`G4`, `M400`, `M600`...), conserva la secuencia original y después vuelve al punto correcto.

### Comentarios `BRICK:` del G-code

| Comentario | Significado |
| --- | --- |
| `BRICK: Surface Travel` | Travel original entre líneas de una superficie StepWeave, con la nueva Z añadida |
| `BRICK: Travel (no-retraction)` | Travel de menos de 1,5 mm, o solo un cambio de Z |
| `BRICK: Retraction` | Retracción antes de un travel largo |
| `BRICK: Wipe` | Limpieza sobre la última línea extruida mientras se retrae |
| `BRICK: Z-Hop Up` | Subida antes de un travel largo |
| `BRICK: Travel` | Travel largo, incluidos los que van a un puente o vuelven de él |
| `BRICK: Z-Hop Down` | Bajada a la altura de la siguiente extrusión |
| `BRICK: Unretract` | Recuperación del filamento retraído |
| `BRICK: Feed Rate` | Restaura la velocidad de la siguiente extrusión |
| `BRICK: Change to Relative Extrusion` | Solo con extrusión absoluta: cambio a `M83` |
| `BRICK: Return to Absolute Extrusion` | Solo con extrusión absoluta: vuelta a `M82` |
| `BRICK: Resets the Extruder absolute position` | Solo con extrusión absoluta: restaura E con `G92` |

## Superficies StepWeave

### Superficies inferiores

Por defecto, el script procesa como superficies StepWeave:

```text
Bottom fill
Solid infill
Bottom surface
Internal solid infill
```

Estos tipos corresponden a las denominaciones usadas por OrcaSlicer, PrusaSlicer y Bambu Studio.

### Superficies superiores

El entrelazado de la última capa superior está desactivado por defecto. Para activarlo:
```bash
python stepweave_bricklayers.py modelo.gcode -enableFloorTopLayer 1
```

> Esta opción requiere que `-enableFloor` esté activado (`1`).

### Límites de seguridad

El desplazamiento vertical se calcula como:
```text
surface_offset = max(altura_capa / 3, 20 % del diámetro de boquilla)
```

Si el desplazamiento calculado supera el 70% del diámetro de boquilla, el script desactiva automáticamente el entrelazado de superficies para esa impresión y conserva el G-code original de la superficie.

### **Generador de perímetros** and **Orden de impresión de perímetros**:

Es importante configurar **Generador de perímetros** en *`Clásico`* (Classic), y el **Orden de impresión de perímetros** en *`Interior/Exterior`* (Inner/Outer)
para una correcta detección del trazado de las líneas en los perímetros.

![Perímetros](./img/Captura_perimetros.png)

### Comportamiento con perfiles de Bambu Lab

En el perfil de Bambu Lab, el ajuste **Arc fitting** puede introducir arcos `G2`/`G3` en zonas cercanas al relleno sólido interno. Esos arcos pueden:

* Interferir con la captura de la superficie StepWeave.
* Alterar la posición inicial de los travels posteriores.
* Provocar arcos de gran radio que se salen de los límites de la impresora.

Para evitarlo:

1. Abre **OrcaSlicer**.
2. Ve a **Calidad** (*Quality*).
3. Entra en **Precisión** (*Precision*).
4. Desactiva **Ajuste de arcos** (*Arc fitting*).

> Desactivar *Arc fitting* evita ese problema y permite que el script funcione correctamente con el perfil de Bambu.

![Arc fitting](./img/Captura_arcos.png)

En Klipper, no suele estar activada esta característica, pero se recomienda desactivarla en caso que lo esté.

## Solución de problemas

### El script no parece ejecutarse

Comprueba que:

* La ruta del script en OrcaSlicer es correcta.
* El archivo `stepweave_bricklayers.py` tiene permisos de lectura.
* Python está instalado y disponible en el sistema.
* El G-code de salida contiene comentarios `BRICK:`.

### No aparece el entrelazado

Comprueba que:

* `-enableFloor` está en `1`.
* La capa actual es igual o superior a `-startAtLayer`.
* El modelo tiene superficies sólidas inferiores.
* La altura de capa y el diámetro de boquilla permiten un desplazamiento seguro.
* En perfiles Bambu, *Arc fitting* está desactivado.

### Aparecen arcos gigantes o movimientos fuera de límites

Esto suele indicar que un arco `G2`/`G3` ha perdido su travel de posicionamiento previo. En perfiles Bambu, desactiva **Arc fitting** en **Calidad → Precisión**.

### El G-code se genera como binario

El script no admite G-code binario. En el slicer, desactiva la opción de generar G-code binario si está disponible.

## Registro y depuración

Por defecto, el script genera un archivo de registro junto al script:
```text
stepweave_bricklayers_log.txt
```

Este archivo puede ayudar a diagnosticar problemas de:

* Travels perdidos.
* Cambios de capa.
* Superficies no detectadas.
* Errores de argumentos.
* G-code binario.

Para ejecutar sin registro:
```bash
python stepweave_bricklayers.py modelo.gcode -noLogging
```

## Registro de cambios

### v0.2.1-WS0.1.5

* Los valores por defecto del código coinciden ahora con los documentados: `-protectBridges 1` y `-detectBridgeLayers 0`.
* Corregidos los desplazamientos erráticos y las líneas extruidas en diagonal que cruzaban la pieza.

  | Antes (WS0.1.4) | Después (WS0.1.5) |
  | :---: | :---: |
  | <img src="./img/desplazamientos.png" alt="MultiBenchy antes: líneas extruidas cruzan el hueco entre dos paredes" width=400> | <img src="./img/desplazamientos-fix.png" alt="MultiBenchy después: las líneas cruzadas ya no aparecen" width=400> |

* Los travels ya no se parchean uno a uno. Un paso final (`stitch`) garantiza que cada extrusión empieza donde empezaba en el G-code original: si dos extrusiones seguían siendo consecutivas se conservan sus movimientos originales; si no, se sustituyen por un único travel directo con retracción, wipe y Z-hop.
* Corregida la pérdida de puentes cuando una capa tenía más de uno y `-protectBridges 1`.
* Corregidas las paredes repetidas o perdidas cuando OrcaSlicer continúa una pared interior en la capa siguiente sin repetir `;TYPE:`.
* Corregidas las paredes interiores seguidas directamente de relleno sólido o de un puente, que no se procesaban.
* Se conservan los comandos (ventilador, `EXCLUDE_OBJECT`, `M624`/`M625`) situados entre paredes interiores o dentro de superficies StepWeave.
* La retracción y las velocidades de los travels generados se toman de los movimientos del propio G-code.
* Comentarios `BRICK:` que ya no se generan, y lo que aparece en su lugar:

| Antes | Ahora |
| --- | --- |
| `Surface Return to Layer Z` | `Travel (no-retraction)` o `Z-Hop Down` |
| `Calculated to next coordinate` | `Travel` o `Travel (no-retraction)`, solo si hace falta |
| `Travel to Bridge Start`, `Travel after Bridge Capture` | `Travel` o `Travel (no-retraction)` |
| `Travel Fix Up`, `Target Position` | `Z-Hop Up`, `Travel` y `Z-Hop Down` |
| `Surface Feed Rate`, `FeedRate`, `Feed Rate (no wipe)` | `Feed Rate` |
| `Surface Interleaving - Relative Extrusion` / `- Absolute Extrusion` | `Change to Relative Extrusion` / `Return to Absolute Extrusion` |
| `Restore Absolute Extruder Position` | `Resets the Extruder absolute position` |

* Eliminados del registro los mensajes de diagnóstico `DBG BRIDGE ...`.

### v0.2.1-WS0.1.4

* `-protectBridges` pasa a estar activado por defecto (`1`).
* `-detectBridgeLayers` pasa a estar desactivado por defecto (`0`).
* Cambiado el orden de evaluación de los parámetros de puentes: `-protectBridges` tiene prioridad sobre `-detectBridgeLayers`.
* La detección de capas con puentes (`-detectBridgeLayers 1`) solo se aplica si se desactiva explícitamente `-protectBridges 0`.
* La cabecera del G-code y la salida por consola muestran el estado de `Protect Bridges` y `Detect Bridges`.

### v0.2.1-WS0.1.3

* Añadida la opción `-detectBridgeLayers` (activada por defecto, `1`) que detecta las capas con puentes y las omite del proceso de BrickLayers.
* Añadida la opción `-protectBridges` (valor por defecto `0`) para proteger los puentes frente al desplazamiento de perímetros de Brick Layers.
* Al activar `-protectBridges`, se captura el bloque completo `;TYPE:Bridge` (incluyendo anchos, velocidades, `M106` y movimientos) en `pending_bridge_lines`.
* El bloque de puente capturado se reinyecta inmediatamente después de `generate_deffered_perimeters(...)`, antes de la siguiente llamada con la altura de capa sin alterar.
* Añadido travel sin extrusión (`BRICK: Travel to Bridge Start`) antes del bloque inyectado, para posicionar la boquilla en el inicio real del puente.
* Añadido travel sin extrusión (`BRICK: Travel after Bridge Capture`) al terminar la captura, desde el inicio del puente hasta su posición final, para que la secuencia principal continúe sin huecos.
* Exclusión mutua entre `-protectBridges` y `-detectBridgeLayers`: activar uno desactiva automáticamente el otro.
* Cuando `-protectBridges` está activo, la capa con puente ya no se añade a `layers_to_ignore`; se procesa con Brick Layers y el puente se captura/reubica.
* Mensajes de diagnóstico ampliados: `DBG INIT`, `DBG TYPE CHANGE`, `DBG BRIDGE START`, `DBG BRIDGE END`, `DBG BRIDGE LINE[n]`, `DBG BRIDGE TRAVEL` y `DBG BRIDGE INJECT`.

### v0.2.1-WS0.1.2

* Corregido el retorno de superficie `Surface Return to Layer Z`.
* El retorno ahora conserva la posición XY de la última extrusión en lugar de volver al inicio de la última línea de relleno.
* Eliminada la sobrescritura de `last_non_internal_perimeter_xy_line` por parte del retorno de superficie.
* Preservada la cadena original de travels necesaria para el siguiente feature.
* Mejorada la compatibilidad con el perfil de Bambu Lab X1 Carbon.
* Evitados arcos gigantes causados por la pérdida del travel previo a un `G3`.
* Mantenida la compatibilidad con perfiles Klipper genéricos.

### Base

* Basado en **BrickLayers v0.2.1** de Geek Detour.
* Añadido StepWeave para el entrelazado de superficies sólidas.

## Agradecimientos

Este proyecto existe gracias al trabajo original de **Geek Detour**, creador de **BrickLayers**, la técnica de post-procesado que redistribuye los perímetros internos entre capas para mejorar la resistencia de las piezas impresas en 3D.

Puedes encontrar su proyecto original en:

* [BrickLayers — Geek Detour](https://github.com/GeekDetour/BrickLayers)

Gracias por compartir el trabajo original y hacerlo accesible para la comunidad.

## Licencia

Este proyecto se distribuye bajo la **GNU General Public License v3.0 (GPL-3.0)**, la misma licencia del proyecto original [BrickLayers de Geek Detour](https://github.com/GeekDetour/BrickLayers).

Al ser un fork de BrickLayers, StepWeave on BrickLayers hereda y respeta los términos de la GPL-3.0. Esto significa que:

* Puedes usar, estudiar, modificar y redistribuir el script.
* Cualquier obra derivada debe distribuirse también bajo GPL-3.0.
* El código fuente debe estar disponible cuando se distribuya una versión modificada.
* No se ofrece ninguna garantía; el uso del script es bajo tu propia responsabilidad.

La licencia completa está disponible en el repositorio original:

* [Licencia GPL-3.0 de BrickLayers](https://github.com/GeekDetour/BrickLayers/blob/main/LICENSE)
