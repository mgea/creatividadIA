---
title: P1 Creación Personaje
parent: Prácticas
nav_order: 1
has_children: true
layout: home 
---



## Práctica 1B: Creación de la Historia, Diseño de Personaje y Primer Interactivo

_Prácticas de la asignatura Creatividad e Innovación Audiovisual-B · Actualización Diciembre 2026_ 

El objetivo de esta primera iteración (**Paso 1 · LeanUX**) es sentar las bases del universo narrativo (*worldbuilding*), diseñar la identidad visual y psicológica de los protagonistas mediante **IA generativa**, producir las primeras píldoras audiovisuales e interactivas y desplegar el catálogo web vivo del proyecto en **GitHub Pages** utilizando **[TSBuilder](https://github.com/mgea/TSBuilder)**.



## Resumen de Entregables (Paso 1)

1. **Despliegue del portal en GitHub Pages (`TSBuilder`):** Repositorio activo con la sinopsis de la historia, créditos del equipo y catálogo inicial estructurado.
2. **Ficha de Personaje (*Character Sheet*):** Biografía, rasgos psicológicos, hoja de referencia visual consistente generada con IA y atribución de *prompts*/fuentes.
3. **Galería Multimedia (Clips con Google Flow):** Piezas breves de vídeo atmosférico o presentación del personaje/escenario alojadas en el catálogo.
4. **Primer Interactivo del Personaje:** Widget embebido en el portal creado con **H5P / Lumi** (o personaje conversacional en **Character.AI** / **Gemini Storybook**) para explorar su comportamiento.



## 1. Despliegue del Repositorio en GitHub Pages (`TSBuilder`)

En lugar de utilizar un repositorio estático aislado, todo el proyecto transmedia crecerá de forma incremental sobre **[TSBuilder](https://github.com/mgea/TSBuilder)**, un gestor de catálogo de contenido multimedia transmedial preparado para publicarse directamente en **GitHub Pages**.

### Pasos de configuración inicial:

1. Acceder al repositorio base **[https://github.com/mgea/TSBuilder](https://github.com/mgea/TSBuilder)** y realizar un **Fork** (o usar como plantilla) en la cuenta de GitHub del equipo.
2. Activar **GitHub Pages** en *Settings → Pages* (rama `main` / carpeta raíz) para obtener la URL pública del proyecto.
3. Editar la portada y los metadatos del proyecto incluyendo:
   * **Título de la historia** y lema (*tagline*).
   * **Sinopsis breve** (entre 80 y 120 palabras) definiendo el universo, el protagonista y el conflicto central.
   * **Integrantes del equipo** y roles asignados.
   * **Índice inicial de contenidos** (Ficha de personaje, Galería multimedia, Interactivo).

---

## 2. Creación de la Historia y Ficha de Personaje (*Character Sheet*)

Cada equipo desarrollará una biblia mínima de personaje combinando escritura creativa y dirección artística asistida por IA.

### A. Contenido narrativo de la ficha

* **Identidad y biografía:** Nombre, edad, ocupación, contexto histórico/ficcional y trasfondo.
* **Psicología y motivación:** Rasgos de carácter, objetivo principal (*finalidad*), miedos, contradicciones y **frase célebre** (*cita*) característica.
* **Documentación del proceso:** Fuentes de inspiración (referentes literarios, cinematográficos o estéticos), herramientas empleadas y registro de los *prompts* principales utilizados.

### B. Diseño visual consistente con IA (*Character Sheet*)

Para mantener coherencia estética en las siguientes prácticas (2B y 3B), se recomienda generar una **hoja de modelo (*Character Sheet*)** que incluya vistas de cuerpo entero, planos medios y distintas expresiones faciales sobre fondo neutro:

* **Herramientas recomendadas:** **[Whisk (Google Labs)](https://labs.google/fx/tools/whisk)** (ideal para mezclar sujeto, escena y estilo mediante referencias visuales), **[Gemini / Nano Banana](https://gemini.google/es/overview/image-generation/?hl=es-ES)** o **[Krea AI](https://www.krea.ai/)**.

* **Ejemplo de estructura de *prompt* para Character Sheet:**

  > *"Character design sheet of [nombre y descripción física del personaje], wearing [vestuario detallado], front view, side view, and three facial expressions (determined, surprised, worried), clean neutral light-gray background, [estilo artístico: ej. graphic novel / painterly sci-fi / Ghibli-inspired], consistent lighting, high detail, 16:9"*

* **Referente del curso:** Consulta la ficha completa y recursos de **[@FedeCat2Bot](https://github.com/mgea/CRIAv/tree/main/recursos/fedecatbot)** en el repositorio de la asignatura[cite: 8].

---

## 3. Galería Multimedia: Vídeos Generativos con Google Flow

Para dotar de atmósfera cinematográfica al universo narrativo desde la primera entrega, cada equipo producirá **1 o 2 clips breves de vídeo (5–15 segundos)** destinados a la galería multimedia de `TSBuilder`:

* **Herramienta principal:** **[Google Flow](https://labs.google/flow/about)** (entorno de creación cinematográfica con IA de Google Labs que permite animar fotogramas clave, controlar movimientos de cámara y mantener continuidad visual entre planos).
* **Tipos de piezas sugeridas:**
  * **Retrato en movimiento (*Living Portrait*):** Animación sutil del personaje principal en su entorno habitual (partiendo de la imagen generada en el *Character Sheet*).
  * **Plano de situación (*Establishing Shot*):** Recorrido visual por el escenario principal donde transcurre la historia (ciudad futurista, laboratorio, paisaje histórico, etc.).
* **Integración:** Exportar los vídeos en formato `.mp4` optimizado (o enlazarlos en el catálogo de `TSBuilder` junto con su título, descripción narrativa y *prompt* utilizado).

---

## 4. Primer Contenido Interactivo del Personaje

Para que la audiencia pueda interactuar con el universo y conocer cómo piensa o reacciona el personaje desde el primer día, cada equipo creará una **pieza interactiva ligera** embebida en su portal `TSBuilder`.

### Opción A · Widget Interactivo Web con H5P / Lumi (Recomendada para redes y web)

**[H5P](https://h5p.org/)** permite crear contenidos HTML5 interactivos y reutilizables que se incrustan fácilmente mediante `<iframe>` en GitHub Pages y se comparten en redes sociales[cite: 8]. Puede desarrollarse localmente o en la nube con **[Lumi Education](https://lumi.education/es/)** (Windows/Mac/Linux/Web)[cite: 8]:

* **Modalidad 1 — *Personality Quiz* (Test de afinidad):** El usuario responde preguntas narrativas para descubrir qué personaje o facción de la historia encaja con su personalidad.
  * *Especificación:* [H5P Personality Quiz](https://h5p.org/personality-quiz)[cite: 8]
  * *Ejemplo reusable:* [¿Qué personaje de Star Wars eres?](https://h5p.org/h5p/embed/1076188)[cite: 8]
* **Modalidad 2 — *Branching Scenario* (Escenario ramificado breve):** Una pequeña conversación o toma de decisiones con el personaje que desemboca en distintos finales según las respuestas elegidas.
  * *Especificación y guía:* [H5P Branching Scenario](https://h5p.org/branching-scenario) · [Tutorial oficial](https://h5p.org/tutorial-branching-scenario)[cite: 8]
  * *Ejemplo de referencia:* [FedeCatBot: La rebelión de los Gato-Robots](https://h5p.org/h5p/embed/1099481)[cite: 8]

### Opción B · Personaje Conversacional o Libro Narrado con IA (Complementaria)

* **Chatbot de rol en [Character.AI](https://character.ai/):** Configurar un agente conversacional entrenado con la identidad, tono y contexto del personaje (ver ejemplo [FedeCatBot](https://character.ai/character/SP0I8maE/fede-cat-robot-photographer-filmmaker)) y enlazarlo en su ficha.
* **Cuento interactivo ilustrado en [Gemini Storybook](https://gemini.google.com/gem/storybook):** Crear un relato breve ilustrado y narrado que sirva como prólogo de la historia.

---

## 5. Lista de Comprobación antes de la Entrega (23/03)

- [ ] **URL pública activa** en GitHub Pages funcionando con la plantilla `TSBuilder`.
- [ ] **Sinopsis (80–120 palabras)** y nombres de todos los miembros del equipo visibles en la portada
- [ ] **Ficha de personaje** completa (biografía, psicología, frase célebre, *Character Sheet* y atribución de *prompts*/fuentes)
- [ ] **Al menos un vídeo generativo** creado con Google Flow (o herramienta equivalente) publicado en la galería multimedia.
- [ ] **Un recurso interactivo funcional** (H5P/Lumi incrustado o enlazado) accesible sin errores desde el catálogo











--



# Práctica 1B. Creación de personaje para storytelling

_Prácticas de asignatura Creatividad e Innovación Audiovisual-B._ [<- Volver a menu principal](https://github.com/mgea/CRIAv)

El objetivo de esta práctica es seguir desarrollando y avanzando en la historia mediante la creación de un personaje que será el protagonista del resto de prácticas. 

La práctica consta de las siguientes partes: 

* FICHA PERSONAJE  
* UN JUEGO/QUIZZ  Un pequeño juego (quizz) que esté relacionado  
* Documentación del trabajo (preliminar) en Github.

### Ficha del personaje 

En esta ficha se debe incluir una imagen y pequeña biografía del personaje que se quiere desarrollar, con alguna información clave 
acerca de su personalidad (carácter, finalidad, fase famosa, etc.). Se debe incluir además información acerca de cómo se ha desarrollado 
(fuentes de inspiración, atribución de la imagen, etc.). 

Enlace a ejemplo completo de [@FedeCat2Bot](https://github.com/mgea/CRIAv/tree/main/recursos/fedecatbot) 

### Interactivo del personaje (para difundir por redes sociales) usando H5P/Lumi


Además, crearemos un pequeño producto interactivo para conocer cómo se comporta el personaje. 
En años anteriores nos centramos en la creación de un chatbot en Telegram, si bien este año nos centraremos en hacer un widget interactivo en H5P 
que se puede distribuir fácilmente por redes sociales. 
Usaremos la tecnología H5P (https://h5p.org) con un  contenido reusable interactivo que puede ser del siguiente tipo (a elegir):

* Personality Quizz https://h5p.org/personality-quiz
  * Ejemplo (reusable) ¿Qué personaje de 'Star Wars' eres?  https://h5p.org/h5p/embed/1076188 

* Branching Scenario https://h5p.org/branching-scenario 
  * Ejemplo: FedeCatBot: La rebelión de los Gato-Robots  https://h5p.org/h5p/embed/1099481 

Tutorial: https://h5p.org/tutorial-branching-scenario 

Lumi (https://lumi.education/es/) es una plataforma moderna que permite crear interactivos de H5P con editores locales para Windows/Mac/Linux y también en la nube. 
Además permite hacer un seguimiento de visitas, resultados, etc. 


### Documentación (preliminar) del proyecto en Github 

Una vez realizado una copia (fork) del repositorio https://github.com/mgea/my_storytelling editaremos el fichero readme.md 
con la información que tenemos de nuestro personaje e historia  donde se deberá incluir la siguiente información: 

* Nombre de la historia:
* Breve descripción (sinopsis de 80-120 palabras máximo)
* Enlace (o incrustación) de la ficha del personaje(s)
* Enlace al juego interactivo
* Nombre de los participantes




<- [Volver a Prácticas](readme.md)



