![](https://github.com/FPGAwars/workshops/raw/master/2016-11-05-OSHWDem16/images/workshop-oshwdem16-1.jpg)

## Ficha
* **Título**: Taller sobre FPGAs libres
* **Repositorio**: [2016-11-05-OSHWDem16](https://github.com/FPGAwars/workshops/tree/master/2016-11-05-OSHWDem16)
* [Transparencias de la introducción](http://www.slideshare.net/JesusArroyoTorrens/20161105-oswdem16-intro)
* [Transparencias del taller](http://www.slideshare.net/JesusArroyoTorrens/20161105-oswdem16-workshop)
* **Evento**: [OSHWDem 16](http://oshwdem.org/category/oshwdem-2016/)
* **Lugar**: [Museo Domus](http://mc2coruna.org/domus/), A Coruña
* **Organización**: [OSHWDem 16](http://oshwdem.org/category/oshwdem-2016/)
* **Ponente**: [Jesús Arroyo](https://github.com/Jesus89)
* **Duración**: 2 horas
* **Asistentes**: 40 personas
* **Fecha**: 05 de Noviembre de 2016
* **Fotos**: [Juan González](https://github.com/Obijuan)
* **Destacado**: Este ha sido el **Segundo taller sobre FPGAs libres dado en España**, y uno de los primeros del mundo.

## Resumen

**Taller de FPGAs libres**. Se comienza con una charla teórica de 30 minutos para dar una visión sobre el mundo de las FPGAs libres. Luego se reparten FPGAs a los asistentes y se procede a instalar desde cero todas las herramientas para trabajar con ellas: **Icestudio**, **Apio** y **Apio-IDE**. Se muestran ejemplos "hola mundo" (encender leds, contadores, puertas lógicas...) para que los asistentes los sinteticen y carguen en las placas con FPGA libres: iCEstick, iCE40HX-8K e IceZUM Alhambra.

Se ha distribuido un pen drive con las **herramientas más pesadas descargadas**: https://drive.google.com/open?id=0B03EHG4pM6iGaUx1Q3BoUEpvbVk.

NOTA: el filtrado de puertos en la red Wifi (ping no disponible) ha dificultado la instalación del virtualenv y apio en Icestudio.

## Descargas

| Fichero          |   Descripción  
|------------------|----------------  
| [slides.odp](https://github.com/FPGAwars/workshops/blob/master/2016-11-05-OSHWDem16/presentation/slides.odp)             |  Guión de actividades. Formato LibreOffice
| [slides.pdf](https://github.com/FPGAwars/workshops/blob/master/2016-11-05-OSHWDem16/presentation/slides.pdf) | Guión de actividades. Formato PDF       
| [slides-intro](http://www.slideshare.net/JesusArroyoTorrens/20161105-oswdem16-intro)  | Transparencias de introducción.

## Fotos
* [Album de fotos completo en Google](https://goo.gl/photos/gHqb6zMsQAeMd4fD8)

## Conclusiones

Este ha sido un **taller de testing**, con unos **40 asistentes**. Ellos traían sus ordenadores portátiles con distintos sistemas operativos: Windows, Linux y Mac. Se han utilizado distintas FPGAs libres. Éste es el feedback recibido:

* **Puertos de la red cerrados!**: En las dos redes Wifi proporcionadas para el taller el **puerto del ping** estaba **cerrado**. Esta situación impedía que Icestudio detectara la conexión a internet, por lo que se distribuyó una versión *hotfix* que suprimía la comprobación de ping. **Propuesta de mejora**: implementar un nuevo sistema de detección de internet y añadir un parámetro para habilitar/deshabilitar la comprobación de conexión a internet.

* **Distribuir Icestudio con el backend**: Incluir en el empaquetado el virtualenv de Python además de los paquetes de apio en la distribución de Icestudio. Esto permitirá utilizar Icestudio 100% stand alone, sin necesidad de instalar Python ni la toolchain. Se propone además que, posteriormente a hacer una actualización de la toolchain, se pueda retornar a la "toolchain de fábrica" a través del menú.

* **Analizar los drivers en Windows 10**: Al incluir las herramientas de los drivers desde Icestudio se simplifica la instalación de estos. Sin embargo parece que en determinadas versiones de Windows 10 no es posible instalar los drivers para las FPGAs (libusbK) utilizando Zadig. **Propuesta de mejora**: analizar distintas versiones de Windows 10 y encontrar la forma de instalar los drivers correctamente.

* **Homebrew en Mac**: Muchos usuarios no tenía instalado homebrew. Además parece que hay dificultades para ejecutar homebrew desde nodejs puesto que en ocasiones no encuentra el binario. **Propuesta de mejora**: Sugerir la instalación automática de homebrew desde Icestudio si éste no está instalado. Al instalarse debe ser accesible desde nodejs.

* **Ayudante de taller**: El número de asistentes en el taller ha puesto de manifiesto la necesidad de contar con el apoyo de una persona que dé soporte para resolver dudas de forma individualizada a los asistentes. **Propuesta de mejora**: si el número de asistentes supera las 15-20 personas, en la medida de lo posible se intentará formar a una persona de apoyo para el taller.


## Más información

* [FPGAs ICE40 de Lattice](http://www.latticesemi.com/Products/FPGAandCPLD/iCE40.aspx)
* [Proyecto Icestorm](http://www.clifford.at/icestorm/)
* [Repo github del icestorm](https://github.com/cliffordwolf/icestorm)
* [APIO](https://github.com/FPGAwars/apio)
* [APIO-ide](https://github.com/FPGAwars/apio-ide)
* [Icestudio](https://github.com/FPGAwars/icestudio)
* [Tarjeta entrenadora Icestick](http://www.latticesemi.com/icestick)
* [Tarjeta entrenadora Go-board](https://www.nandland.com/blog/go-board-introduction.html)
* [Tarjeta Entrenadora iCE40-HX8K Beakout Board](http://www.latticesemi.com/en/Products/DevelopmentBoardsAndKits/iCE40HX8KBreakoutBoard.aspx)
* [Tarjeta Entrenadora Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Tarjeta Entrenadora Icoboard](http://icoboard.org/icoboard-1-0.html)
* [Tarjeta Entrenadora Mystorm](https://folknologylabs.wordpress.com/2016/08/17/the-lull-before-the-storm/)
* [Tarjeta entrenadora iCE40HX1K-EVB (Olimex)](https://www.olimex.com/Products/FPGA/iCE40/iCE40HX1K-EVB/open-source-hardware)
* [Kicad: Herramienta libre de diseño de PCBs](http://kicad-pcb.org/)
* [FPGAwars](http://fpgawars.github.io/)
* [Tutorial: Diseño digital para FPGAs, con herramientas libres](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki)

## Créditos
* Proyecto Icestorm, por [Clifford Wolf](https://github.com/cliffordwolf)
* Apio, por [Jesús Arroyo](https://github.com/Jesus89)
* Icestudio, por [Jesús Arroyo](https://github.com/Jesus89)
* Tarjeta Icezum Alhambra v1.1, por [Eladio Delgado](https://twitter.com/EladioDM)
* Logo de FPGAwars, por Juanillo Pino

## Agradecimientos

* A toda la gente de [BricoLabs](http://bricolabs.cc/), por la organización de la OSHWdem. ¡Muchas gracias!
* Al [museo Domus](http://mc2coruna.org/domus/) de Coruña, lugar donde se celebró la OSHWdem. ¡Muchísimas gracias!
* A **Alejandro Taracino** ([Alex TC](https://twitter.com/TCRobotics)), por toda su ayuda y por invitarnos a participar en la OSHWDem. ¡Muchas gracias!




