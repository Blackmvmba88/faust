# Faust - Lenguaje de Programación para Aplicaciones y Plugins de Audio

## Grame, Centre National de Creation Musicale: <https://www.grame.fr>

Estado de compilación: [![Ubuntu](https://github.com/grame-cncm/faust/actions/workflows/ubuntu.yml/badge.svg)](https://github.com/grame-cncm/faust/actions/workflows/ubuntu.yml) [![MacOS](https://github.com/grame-cncm/faust/actions/workflows/macos.yml/badge.svg)](https://github.com/grame-cncm/faust/actions/workflows/macos.yml) [![Windows](https://github.com/grame-cncm/faust/actions/workflows/windows.yml/badge.svg)](https://github.com/grame-cncm/faust/actions/workflows/windows.yml)

## Introducción

Faust (Functional Audio Stream) es un lenguaje de programación funcional diseñado específicamente para el procesamiento de señales y síntesis en tiempo real. Una característica distintiva de Faust es que está completamente compilado.

El compilador de Faust traduce especificaciones DSP en código muy eficiente para varios lenguajes (C++, C, JAVA, LLVM IR, WebAssembly, etc.) trabajando a nivel de muestra. Está dirigido a aplicaciones de procesamiento de señales de alto rendimiento, bibliotecas y plugins de audio para una variedad de plataformas y estándares de audio. Una misma especificación de Faust puede usarse para generar fácilmente varios tipos de aplicaciones independientes nativas, aplicaciones iOS y Android, así como plugins de Csound, LADSPA, Max/MSP, PD, Q, SuperCollider, VST, AU, etc. (consulte el README en la carpeta `/architecture` para obtener una lista exhaustiva).

Si bien hay colaboradores de Faust en todo el mundo, Faust se está desarrollando principalmente en Grame, Centre National de Creation Musicale (<https://www.grame.fr>), su lugar de nacimiento.

## Versiones y Ramas

La distribución de Faust se puede descargar en el repositorio de Faust en Github: <https://github.com/grame-cncm/faust>. Los paquetes de versiones oficiales también están disponibles aquí: <https://github.com/grame-cncm/faust/releases>.

En las siguientes subsecciones, se proporcionan detalles sobre las ramas del repositorio.

### `master`

`master` es la rama principal de Faust. Puede compilar en diferentes lenguajes: C, C++, JAVA, LLVM IR, WebAssembly, etc. Gracias a su capacidad para generar LLVM IR y al usar LLVM JIT, Faust es "integrable" en cualquier programa C++ a través de una biblioteca llamada `libfaust`, que es necesaria para algunos proyectos hermanos de Faust como FaustLive, FaucK, faustgen~, etc.

### `master-dev` (Rama de Desarrollo Preferida)

`master-dev` es la sub-rama de desarrollo de `master`. Es utilizada por los desarrolladores de Faust para hacer commit de sus cambios y puede considerarse como "la rama principal de desarrollo". El objetivo es asegurarse de que `master` esté siempre funcional. Las fusiones entre `master-dev` y `master` se realizan típicamente al hacer un lanzamiento.

También hay disponibles ramas más experimentales, pero no están documentadas aquí.

## Descripción General de la Distribución de Faust

Esta es una descripción general del contenido de las carpetas de nivel superior de la distribución de Faust. La mayoría de estas carpetas contienen su propio README que describe su contenido con más detalle.

	architecture/          : los archivos de arquitectura actualmente soportados
	build/                 : herramientas y scripts de compilación (basados en cmake)
	benchmark/             : herramientas para medir el impacto de varias opciones del compilador
	compiler/              : fuentes del compilador de Faust
	debian/                : archivos para instalación en Debian
	documentation/         : documentación para desarrolladores de Faust
	examples/              : ejemplos de programas Faust organizados por categorías
	installer/             : varios instaladores para distribuciones Linux
	libraries/             : bibliotecas DSP
	syntax-highlighting/   : soporte para resaltado de sintaxis para varios editores
	tests/                 : varias pruebas
	tools/                 : scripts adicionales fáciles de usar (faust2...) para producir binarios y plugins
	windows/               : recursos relacionados con Windows

## Bibliotecas y Dependencias Adicionales

Las bibliotecas de Faust ahora están en un [proyecto separado](https://github.com/grame-cncm/faustlibraries) e incluidas como un submódulo de git.

El proyecto [oboe](https://github.com/google/oboe) está incluido como submódulo en dos lugares diferentes: `architecture/android/app/oboe` y `architecture/smartkeyboard/app/oboe`.

El proyecto [faust2ck](https://github.com/ccrma/faust2ck) está incluido como submódulo en `tools/faust2ck`.

El proyecto [py2max](https://github.com/shakfu/py2max) también está incluido como submódulo en `architecture/max-msp/py2max`.

El proyecto [node-matcher-plugin](https://github.com/nuchi/node-matcher-plugin) también está incluido como submódulo en `node-matcher-plugin`.

Estos submódulos se sincronizan de vez en cuando en el repositorio principal de Faust usando los siguientes comandos:

    git submodule update --remote --merge
    git add libraries tools/faust2ck architecture/android/app/oboe architecture/smartKeyboard/android/app/oboe architecture/max-msp/py2max node-matcher-plugin
    git commit -m "Faust updated to the latest version of the libraries, faust2ck, oboe, py2max, node-matcher-plugin"
    git push

O para sincronizar solo la carpeta *libraries*:

    git submodule update --remote --merge libraries
    git add libraries 
    git commit -m "Faust updated to the latest version of libraries."
    git push
    
O para sincronizar solo la carpeta *faust2ck*:

    git submodule update --remote --merge tools/faust2ck
    git add tools/faust2ck 
    git commit -m "Faust updated to the latest version of faust2ck."
    git push

O para sincronizar solo la carpeta *py2max* (tenga en cuenta que la versión estable actualmente utilizada de py2max es v0.1.1):

    git submodule update --remote --merge architecture/max-msp/py2max
    git add architecture/max-msp/py2max 
    git commit -m "Faust updated to the latest version of py2max."
    git push
    
O para sincronizar solo la carpeta *node-matcher-plugin*:

    git submodule update --remote --merge node-matcher-plugin
    git add node-matcher-plugin
    git commit -m "Faust updated to the latest version of node-matcher-plugin."
    git push

## Compilación e Instalación

Desde la versión 2.5.18, la compilación e instalación de Faust se basa en [CMake](https://cmake.org/). Para obtener detalles sobre la compilación, debe consultar las [páginas wiki de Faust](https://github.com/grame-cncm/faust/wiki) o ir directamente al [tutorial simple](https://github.com/grame-cncm/faust/wiki/BuildingSimple) para compilar e instalar.

## Uso de los Ejemplos de Faust

La carpeta `/examples` contiene docenas de códigos de ejemplo de Faust organizados por categorías. Hay muchas opciones para usarlos.

### Editor de Faust en Línea

El [Editor de Faust en Línea](https://fausteditor.grame.fr) es una herramienta de configuración cero que proporciona todos los servicios de compilación, incluida la generación de binarios para todas las plataformas y arquitecturas compatibles.

### IDE de Faust en Línea

El [IDE de Faust en Línea](https://faustide.grame.fr) es una herramienta de configuración cero que proporciona todos los servicios de compilación, incluida la generación de binarios para todas las plataformas y arquitecturas compatibles, pero también varias utilidades para el desarrollo de procesamiento de señales.

### Faust Playground

[Faust Playground](https://faustplayground.grame.fr/) es una herramienta en línea para compilar y usar código Faust directamente en un navegador web. Para usar un ejemplo de Faust de la carpeta `/examples`, ¡simplemente arrástrelo y suéltelo en el espacio de trabajo y debería funcionar de inmediato!

### FaustLive

[FaustLive](https://github.com/grame-cncm/faustlive) es un programa diseñado para facilitar la creación de prototipos de códigos Faust. Integra el compilador dinámico libfaust con tecnología LLVM que le permite compilar códigos Faust muy rápidamente en su computadora. Los binarios y paquetes de instalación de FaustLive están disponibles para [Linux, Windows y OSX](https://github.com/grame-cncm/faustlive/releases).

### Scripts y Programas `faust2...`

Los scripts y programas `faust2...` son herramientas de línea de comandos que permiten compilar códigos Faust a cualquiera de los objetivos de Faust soportados ("arquitecturas"). Se colocan en su sistema durante el proceso de instalación de Faust. La forma más rápida de obtener una lista exhaustiva de todos ellos es abrir una ventana de terminal, escribir `faust2` y luego presionar la tecla Tab para autocompletar. Por ejemplo, para compilar un código Faust como una aplicación JACK con una interfaz Qt, ejecute:

	faust2jaqt yourCode.dsp

Los scripts `faust2` más utilizados son:

    faust2alqt              : aplicación ALSA con interfaz Qt
    faust2ladspa            : plug-in LADSPA
    faust2pdf               : diagrama de bloques en pdf
    faust2supercollider     : extensión SuperCollider
    faust2alsa              : aplicación ALSA con interfaz GTK
    faust2faustvst          : plug-in VST
    faust2lv2               : plug-in LV2
    faust2plot              : programa de línea de comandos para depurar DSP (trazado de muestras, etc.)
    faust2svg               : diagrama de bloques SVG
    faust2alsaconsole       : programa de línea de comandos ALSA
    faust2mathdoc           : documentación matemática automática en pdf
    faust2png               : diagrama de bloques en png
    faust2android           : aplicación Android
    faust2graph             : gráfico svg
    faust2puredata          : extensión PureData
    faust2api               : generador de API
    faust2msp               : extensión y patch para MaxMSP 5
    faust2max6              : extensión y patch para MaxMSP 6 (y posteriores)
    faust2ios               : aplicación iOS
    faust2ros               : aplicación ROS
    faust2au                : plugin Audio Unit
    faust2rosgtk            : aplicación ROS con interfaz GTK
    faust2bela              : programa BELA
    faust2jack              : aplicación JACK con interfaz GTK
    faust2netjackconsole    : programa de línea de comandos NetJack
    faust2rpialsaconsole    : programa de línea de comandos ALSA para Raspberry Pi
    faust2caqt              : aplicación CoreAudio con interfaz Qt
    faust2jackconsole       : programa de línea de comandos JACK
    faust2netjackqt         : aplicación NetJack con interfaz Qt
    faust2rpinetjackconsole : programa de línea de comandos JACK para Raspberry Pi
    faust2caqtios           : aplicación iOS con interfaz Qt
    faust2octave            : script de Octave
    faust2csound            : Opcode de CSOUND
    faust2owl               : Programa OWL
    faust2sig               : señal SVG
    faust2jaqt              : aplicación JACK con interfaz Qt

Obviamente, las dependencias correspondientes para cada uno de ellos deben estar instaladas en su sistema para que la compilación sea exitosa. Por ejemplo, si usa `faust2jaqt`, las bibliotecas JACK y Qt deben estar instaladas.

## Documentación y Recursos

* `/documentation/faust-quick-reference.pdf` contiene la documentación más actualizada de Faust.
* `/libraries/doc/library.pdf` contiene la documentación de las bibliotecas DSP de Faust.
* El [sitio web de Faust](https://faust.grame.fr) contiene recursos útiles sobre Faust.
* El [curso en línea de Faust](https://ccrma.stanford.edu/~rmichon/faustWorkshops/course2015/) o el [tutorial Faust Hero in 2 Hours](https://ccrma.stanford.edu/~rmichon/faustTutorials/#faust-hero-in-2-hours) pueden ser buenos puntos de partida para principiantes.
* [El sitio web de Julius Smith](https://ccrma.stanford.edu/~jos) es un recurso increíble sobre diversos temas relacionados con DSP y Faust.

## Agradecimientos

Muchas personas han contribuido al proyecto Faust proporcionando código para el compilador, archivos de arquitectura, bibliotecas, ejemplos, documentación, scripts, informes de errores, ideas, etc.

Me gustaría agradecerles y especialmente a: Fons Adriaensen, Tiziano Bole, Baktery Chanka, Thomas Charbonnel, Damien Cramet, Etienne Gaudrin, Albert Graef, Stefan Kersten, Victor Lazzarini, Matthieu Leberre, Mathieu Leroi, Kjetil Matheussen, Remy Muller, Sampo Savolainen, Nicolas Scaringella, Stephen Sinclair, Travis Skare, Julius Smith, así como a mis colegas en GRAME, en particular: Dominique Fober, Stephane Letz y Karim Barkati, y del proyecto ASTREE: Jerome Barthelemy (IRCAM), Alain Bonardi (IRCAM), Raffaele Ciavarella (IRCAM), Pierre Jouvelot (Ecole des Mines/ParisTech), Laurent Pottier (U. Saint-Etienne)

## Preguntas y Sugerencias

Si tiene preguntas, sugerencias y comentarios, o si desea contribuir al proyecto, hay dos listas de correo disponibles:
- [Lista de Desarrollo](https://lists.sourceforge.net/lists/listinfo/faudiostream-devel)
- [Lista de Usuarios](https://lists.sourceforge.net/lists/listinfo/faudiostream-users)

[Yann Orlarey](https://github.com/orlarey)
