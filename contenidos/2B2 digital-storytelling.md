---
title: 2.2 Digital Storytelling
parent: Contenidos
nav_order: 5
has_children: true
layout: home 
---

El **año 2013** fue destacado por *The New York Times* como el año del [storytelling interactivo](https://www.nytimes.com/newsgraphics/2013/12/30/year-in-interactive-storytelling/). Desde entonces, cada vez se publican más contenidos que proponen una participación activa del lector, tanto en el periodismo digital y los libros interactivos como en la narración audiovisual y la visualización de datos.

Para profundizar en los fundamentos narrativos, Pixar ofrece un curso abierto a través de [Pixar in a Box (Khan Academy)](https://www.khanacademy.org/computing/pixar/storytelling/we-are-all-storytellers/v/storytelling-introb).



|                         Interactivo                          |
| :----------------------------------------------------------: |
| [Diapositivas](./../interactivos/digital_storytelling_diapositivas.html) |

# 1 Definición 

* El **storytelling** es el arte de contar una historia mediante la creación de una atmósfera capaz de conectar emocionalmente con la audiencia, ya sea a viva voz, por escrito o a través de medios digitales con personajes y trama definidos. Cuando incorporamos interacción, el relato evoluciona hacia un sistema dinámico:

  >  *"Interactive storytelling is a medium where the narrative, and its evolution, can be influenced in real-time by a user."* — Porteous, Cavazza, & Charles (2010)

  > *"Interactive Storytelling systems are not 'Games with Stories', but instead should be regarded as interactive simulations of human emotional processes that allow for interaction with the story itself."* — Chris Crawford (2005)



# 2 Características y la Paradoja Narrativa
Toda pieza de narrativa digital interactiva se articula en torno a cuatro componentes clave:

* **Experiencia participativa:** La narración requiere la intervención del usuario o espectador. Según Marie-Laure Ryan (2001), existen dos modalidades principales:
  * *Exploratoria / extractiva:* Navegación hipertextual, órdenes y toma de decisiones externas al mundo ficcional.
  * *Inmersiva:* El usuario habita un entorno con presencia y acciones intrínsecas en la historia.
* **Narración no lineal:** El recorrido no sigue una única secuencia fija; el usuario puede tomar la iniciativa y bifurcar el relato.
* **Motor narrativo (*Storytelling engine*):** Sistema o software que gestiona el estado de la historia y habilita las acciones posibles (dialogar, explorar, decidir).
* **Historia (*Story*):** Personajes, universo narrativo y arco dramático, equiparables a los de una novela o película.

La calidad de esta experiencia depende tanto de la **usabilidad de la interfaz** (claridad en las instrucciones y navegación) como del **engagement** (curiosidad por la trama y motivación para intervenir).

### El desafío de la coexistencia: la paradoja narrativa

Carolyn Handler Miller (2014) formula el principal reto del diseño interactivo como la **paradoja narrativa**, la tensión entre dos fuerzas opuestas:

* **Control del autor:** El creador desea contar una historia dramáticamente coherente y emocionante.
* **Libertad del usuario:** El espectador o jugador quiere sentir que sus decisiones tienen autonomía real.

> El creador debe construir un **"patio de juegos" (*game playground*)** con límites invisibles donde el usuario perciba libertad de acción, mientras la narrativa mantiene una estructura lógica diseñada por el autor.




# 3 Tipologías de digital Storytelling



### 3.1 Vídeo interactivo

* **Kinoautomat (Radúz Činčera, 1967):** Primera experiencia cinematográfica interactiva, estrenada en el Pabellón de Checoslovaquia de la Expo 1967 (Montreal). En una sala con butacas equipadas con dos botones (rojo y verde), un moderador detenía la proyección en cinco puntos de giro para que el público votara el rumbo de la trama. Aunque existían múltiples bifurcaciones, todas convergían en un mismo desenlace: un edificio en llamas. [Ficha en Monoskop](https://monoskop.org/Kinoautomat) · [Vídeo documental en YouTube](https://www.youtube.com/watch?v=B1guIujgzAI).

  ![Kinoautomat en la Expo 1967](https://proyectoidis.org/wp-content/uploads/2023/05/kinoautomat.jpg)

* **Plataformas y videoclips interactivos (Interlude / Eko/ Stornaway):**   [Eko Studio](https://studioapp.eko.com/) ([ficha en MIT Docubase](https://docubase.mit.edu/tools/eko/))  popularizaron el vídeo ramificado en la web con obras como el videoclip interactivo *Like a Rolling Stone* de [Bob Dylan](https://video.bobdylan.com/), donde el espectador cambia de canal televisivo en tiempo real mientras suena la canción. Eko cerró en 2024. La alternativa es: [Stornaway.io](https://www.stornaway.io/) o incluso [H5P]() 

  

  [![Thinking 22 en Eko](https://raw.githubusercontent.com/mgea/CRIAv/main/imgs/eko-thinking22.png)](https://video.eko.com/v/Md4r5n)

  [![Videoclip interactivo de Bob Dylan](https://cdn-p.smehost.net/sites/f6f0621f88184e56b557836255a6628a/wp-content/uploads/2013/11/131119_lars_screen-300x169.jpg)](https://video.bobdylan.com/)

  [Bob-Dylan - Like a rolling stone EKO interactive](https://video.eko.com/v/like-a-rolling-stone/?autoplay=true)





#### Caso de estudio: *Black Mirror: Bandersnatch* (2018)

Estrenada en Netflix ([ficha oficial](https://www.netflix.com/es/title/80988062)), narra la historia de un joven programador en 1984 que intenta adaptar una novela de fantasía ramificada a un videojuego. El espectador toma decisiones binarias que alteran el desarrollo de la película y conducen a **cinco finales principales** (con una duración variable de entre 45 y 120 minutos; 90 minutos en dispositivos sin soporte interactivo).

![Cartel de Black Mirror: Bandersnatch](https://upload.wikimedia.org/wikipedia/en/5/53/Black_mirror_bandersnatch_poster.jpg)

![Diagrama de decisiones y finales de Bandersnatch](https://www.sopitas.com/wp-content/uploads/2019/01/diagrama-bandersnatch-1.jpg)

* Análisis completo de sus rutas y desenlaces: [All Bandersnatch Endings Explained (Vulture)](https://www.vulture.com/2018/12/black-mirror-bandersnatch-all-endings-explained.html).

### 3.2 Documentales interactivos (*i-docs*)

Un **i-doc** es una obra documental multimedia (habitualmente web) donde la narrativa es explorada y configurada por el usuario combinando vídeo, infografías, mapas, audio y visualización de datos. Permite recorrer la historia de forma cronológica, a través de sus protagonistas o guiada por datos.

* **Caso destacado — *Last Hijack Interactive* (2014):** Retrata el fenómeno de los secuestros de barcos en Somalia combinando animación y testimonio real desde múltiples puntos de vista. Ganador del *Digital Emmy Award* a la mejor producción de no ficción en 2015 ([Web del proyecto](http://lasthijack.submarinechannel.com/) · [Ficha en MIT Docubase](https://docubase.mit.edu/projects/last-hijack-interactive/)).

Sandra Gaudenzi (2013) distingue **tres niveles de interactividad** en los *i-docs* (semi-cerrada, semi-abierta y abierta) y **cuatro modos de interacción**: hipertextual, conversacional, experiencial y participativo.

* [**ThePudding**](https://pudding.cool/) 
* [**New York Times**](https://www.nytimes.com/section/magazine) 
* [**Wall Street Journal**](https://www.wsj.com/story)
* [**The Atavist**](https://magazine.atavist.com/)

### 3.3 Videojuegos, Ficción Interactiva y Novelas Visuales

Tras los primeros arcades de los años 70 y 80 (*Pong*, *Space Invaders*, *Pac-Man*), títulos como *Dragon's Lair* (1983) introdujeron secuencias animadas interactivas almacenadas en LaserDisc. En el ámbito estrictamente narrativo destacan dos géneros:

![Zork](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS18BXQGv2oMkr4_x0xdoS_5YRk9lqNFIZPdQBsMhi7s_qSnjsmeqMvx_yN&s=10)



* **Interactive Fiction (IF) / Aventuras conversacionales:** Narrativas donde el texto es el soporte principal y la interacción actúa como motor. Se dividen en dos variantes:

  * *Basadas en analizador de texto (Parser-based):* Estilo clásico de los años 70–80 donde el jugador escribe comandos en lenguaje natural (ej. *"abrir cofre"*, *"ir al norte"*), como en *ADVENT* (*Colossal Cave Adventure*) o *Zork* (1977).
  * *Basadas en elecciones (Choice-based):* Evolución hipertextual heredera de los libros *«Elige tu propia aventura»*, donde el lector selecciona enlaces para avanzar. Cada año se celebra el certamen internacional [IFComp](https://ifcomp.org/).

  ![novela visual](https://i.blogs.es/73050f/ss_56d0a07b2ca57c72eb9c74ca918d49e3cf7a06a6.1920x1080/450_1000.webp)

* **Novelas visuales (*Visual Novels*):** Muy populares en Japón, combinan ilustraciones estáticas de personajes, música, efectos sonoros y cuadros de diálogo con bifurcaciones argumentales que conducen a múltiples finales alternativos.

### 3.4 Long-form Storytelling (Periodismo multimedia de largo formato)

<img src="https://miro.medium.com/max/1400/1*HFpNEQrptkmEHlVBs3kUXw.gif" alt="long scrolling background" style="zoom:25%;" />

El **long-form storytelling** agrupa reportajes periodísticos de no ficción de gran extensión (entre 1.000 y 20.000 palabras) diseñados específicamente para su lectura en pantalla mediante *scrollytelling* (secuenciación por desplazamiento vertical), fotografía a pantalla completa, vídeo ambiental y gráficos interactivos.

* **Claves del formato:** Como señaló David Carr en *The New York Times* (*[Long-Form Journalism Finds a Home](https://www.nytimes.com/2011/03/28/business/media/28carr.html)*, 2011), este género apuesta por la lectura inmersiva multidispositivo y modelos de suscripción o pago por calidad. Plataformas pioneras como [The Atavist](https://atavist.com/) democratizaron su edición multimedia.
* **Ejemplos de referencia:**
  * [*The New York Times Magazine*](https://www.nytimes.com/section/magazine) (especiales multimedia interactivos).
  * [*The Waypoint* (The Washington Post, 2017)](https://www.washingtonpost.com/graphics/world/lesbos/): Reportaje HTML5 dirigido por Zoeann Murphy y Samuel Granados sobre los refugiados en Lesbos, galardonado en los premios [POYI 2017](http://www.poyi.org/74/R26/index.php).
  * Recurso complementario: [Ejemplos y análisis de Digital Storytelling](https://mgea.github.io/PeriodismoMultimedia/content/resources/storytelling.html).

## 4. Herramientas de Creación

* **[Twine](https://twinery.org/):** Herramienta *open source* multiplataforma (Windows, macOS, Web) impulsada por la *Interactive Fiction Technology Foundation* para crear historias no lineales basadas en hipertexto.
* **[Ren'Py](https://www.renpy.org/):** Motor *open source* basado en Python especializado en novelas visuales y juegos narrativos con soporte de imagen, sonido y exportación a escritorio y móviles.
* **[Arcweave](https://arcweave.com/):** Plataforma colaborativa en la nube para diseñar diagramas narrativos interactivos, guiones ramificados y prototipos de videojuegos.
*  **[Stornaway.io](https://www.stornaway.io/)**  Entorno de autoría para producir vídeos interactivos ramificados con decisiones en tiempo real. Alternativa [H5P]() 

## Bibliografía

* Crawford, C. (2005). *Chris Crawford on Interactive Storytelling*. New Riders.
* Gaudenzi, S. (2013). *The Living Documentary: From representing reality to co-creating reality in digital interactive documentary* [Tesis doctoral, Goldsmiths, University of London].
* Miller, C. H. (2014). *Digital Storytelling: A Creator's Guide to Interactive Entertainment* (3.ª ed.). Focal Press.
* Porteous, J., Cavazza, M., & Charles, F. (2010). Applying planning to interactive storytelling: Narrative control using state constraints. *ACM Transactions on Intelligent Systems and Technology (TIST)*, 1(2), 1–21.
* Ryan, M.-L. (2001). *Narrative as Virtual Reality: Immersion and Interactivity in Literature and Electronic Media*. Johns Hopkins University Press.













