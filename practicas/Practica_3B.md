---
title: P3 Storytelling
parent: Prácticas
nav_order: 3
has_children: true
layout: home 
---



# Práctica 3B: Storytelling Interactivo — Novela Visual y Ficción Ramificada

_Prácticas de asignatura Creatividad e Innovación Audiovisual-B_

En esta tercera etapa (**Paso 3 · Producción Final e Integración Transmedia**), cada equipo terminará su universo narrativo desarrollando una **historia interactiva jugable** de estilo *Elige tu propia aventura* (*Choose Your Own Adventure*) o **Novela Visual** (*Visual Novel*), integrando los personajes (*Character Sheet*), clips audiovisuales (**Google Flow**), música y el árbol narrativo prototipado en **ArcWeave** durante las prácticas anteriores

El objetivo es publicar una versión **jugable directamente desde el navegador (Web / HTML5)** y multiplataforma, embebida o enlazada en el catálogo del proyecto **[TSBuilder](https://github.com/mgea/TSBuilder)** en GitHub Pages.

## Resumen de Entregables (Paso 3)

1. **Historia Interactiva Jugable (Novela Visual / Ficción Hipertextual):** Obra completa desarrollada en **Ren'Py** (opción principal) o **Twine** (alternativa web ligera), con personajes visuales, fondos/escenarios, música/efectos de sonido, variables de estado y múltiples finales
2. **Despliegue Web Multiplataforma en GitHub Pages (`TSBuilder`) / Itch.io:** Versión ejecutable online sin necesidad de instalar software (exportación Web de Ren'Py o archivo `.html` autónomo de Twine) integrada en el portal del equipo
3. **Memoria Final en GitHub:** Documento de cierre (readme.md) con la arquitectura final de decisiones, inventario de activos creados con IA y valoración global del proyecto transmedia.



# 1 Elección de Motor de Desarrollo

| Herramienta                                                  | Tipo de experiencia                                          | Exportación y Despliegue                                     | Cuándo elegirla                                              |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **[Ren'Py](https://www.renpy.org/)** *(Recomendada)*         | **Novela Visual completa:** Diálogos sobre caja de texto, *sprites* de personajes con cambios de expresión, fondos panorámicos, música, efectos sonoros, transiciones y variables en Python sencillo[cite: 4]. | Exporta directamente a **Web (HTML5)** (se puede subir a GitHub Pages o Itch.io) multiplataforma. | Ideal cuando el grupo cuenta con *Character Sheets* visuales con varias expresiones y quiere una experiencia cinematográfica. |
| **[Twine](https://twinery.org/)** *(Alternativa Web)*        | **Ficción hipertextual interactiva:** Narrativa basada en pasajes enlazados, condiciones lógicas  imágenes integradas, audio y estética personalizable con CSS. | Genera un único archivo **`index.html`** autónomo listo para alojarse en GitHub Pages. | Recomendada si el peso recae en la literatura ramificada, la exploración tipo *rabbit hole* o si se buscan tiempos de carga instantáneos en móvil. |
| **[Genially](https://www.genial.ly/es)** *(Solo casos excepcionales)* | Presentación o juego de decisiones visual mediante diapositivas ramificadas. | Enlace web público incrustable por `<iframe>` en `TSBuilder`. | Únicamente previa consulta con el profesorado si existen restricciones técnicas graves. |

* **Referencia teórica:** [¿Qué es una novela visual? (Wikipedia)](https://es.wikipedia.org/wiki/Novela_visual) · [Guía rápida de inicio en Ren'Py](https://www.renpy.org/doc/html/quickstart.html)



# 2. Requisitos Narrativos y Técnicos

Para garantizar que la pieza funcione como un capítulo piloto sólido y jugable, debe cumplir los siguientes mínimos:

1. **Duración y estructura ramificada:**
   * Entre **12 y 20 escenas/nodos** (equivalente a unos **5–8 minutos** de lectura/juego por partida).
   * Al menos **3 puntos de decisión significativos** que alteren el desarrollo de la trama.
   * (*Puntuable*) Uso de **variables de estado** (ej. `afinidad`, `pistas`, `valentia`) que desbloqueen opciones ocultas o condicionen el desenlace.
   * Mínimo **2 o 3 finales distintos** (ej. final positivo, final ambiguo y final trágico/oculto).
2. **Puesta en escena audiovisual consistente:**
   * **Personajes (*Sprites*):** Al menos 2 personajes con **2–3 expresiones faciales** distintas (neutra, alegre, enfadada/sorprendida) sobre fondo transparente (`.png`).
   * **Escenarios (*Backgrounds*):** Mínimo 3 decorados en formato panorámico (`1920×1080 px` o `1280×720 px`) coherentes con el estilo visual del proyecto.
   * **Audio inmersivo:** Música de fondo ambiental (*BGM*) y al menos 2 efectos de sonido (*SFX*, ej. pasos, notificación, puerta, clima).
   * *(Opcional)* **Cinemáticas breves:** Inserción de los clips generados con **Google Flow** en la intro o en momentos clave (Ren'Py soporta vídeos `.webm` / `.mp4`).



## 3. Flujo de Producción Asistido por IA

Aprovecha todo el material producido en las prácticas anteriores y apóyate en herramientas de IA para acelerar la producción sin perder el control creativo:

* **De ArcWeave a código Ren'Py / Twine:** Exporta tu guión y árbol de decisiones de la Práctica 2B y pídele a **Gemini** o **Claude** que traduzca las escenas a sintaxis limpia de Ren'Py (`script.rpy`) o Twine, manteniendo las variables y etiquetas (`label`, `menu`, `jump`).
* **Preparación de *Sprites* desde el *Character Sheet*:**
  * Genera las variaciones de expresión facial manteniendo el rostro fijo con **Whisk**, **Bylo.ai** o **Gemini** (ver [Guía de Character Sheet](character-sheet.md)).
  * Elimina el fondo blanco para obtener archivos `.png` transparentes con **[Remove.bg](https://www.remove.bg/)** o **[Adobe Express](https://www.adobe.com/express/feature/image/remove-background)**.
* **Fondos y Escenarios (*Backgrounds*):** Genera vistas limpias sin personajes (`"empty scene, background art only, no characters"`) en formato 16:9 para que los *sprites* destaquen encima sin ruido visual.
* **Banda Sonora y Efectos (*BGM / SFX*):** Compón pistas ambientales en bucle sin letra con **[Suno](https://suno.com/)** o **[Udio](https://www.udio.com/)** (ej. *"ambient synthwave background music loop, instrumental, no vocals"*).



## 4 Bancos de Recursos Libres y Gratuitos 

Si necesitáis completar decorados, iconos de interfaz o efectos de sonido libres de derechos:

* **Assets gratuitos específicos para Ren'Py y Novelas Visuales:**
  * [Itch.io — Free Ren'Py & Visual Novel Assets](https://itch.io/game-assets/free/tag-renpy) (fondos, interfaces GUI, *sprites* y música bajo licencia Creative Commons).
  * [Lemma Soft Forums — Creative Commons Resources](https://lemmasoft.renai.us/forums/viewforum.php?f=52) (comunidad oficial de Ren'Py con recursos libres).
* **Sonidos y Música libre de derechos:**
  * [Freesound.org](https://freesound.org/) (efectos de sonido *SFX* con licencia CC0 / CC-BY)
  * [Pixabay Music & Sound Effects](https://pixabay.com/music/) (música ambiental y efectos gratuitos sin atribución obligatoria).
  * [SoundBible.
* **Generadores modulares de personajes 2D:**
  * [Comicgen](https://gramener.com/comicgen/v1/).
  * [The Spriters Resource.



# 5. Exportación y Despliegue en `TSBuilder`

1. **Compilación Web en Ren'Py:**
   * En el lanzador de Ren'Py, selecciona tu proyecto → **Web (HTML5)** → *Build Web Application*.
   * Prueba la versión web localmente (*Launch Web Application*) y verifica que funciona tanto en ordenador como en navegador móvil (Android/iOS).
2. **Publicación Online:**
   * **Opción A (Directa en GitHub Pages):** Sube la carpeta compilada (`web/`) o el archivo `.html` de Twine a tu repositorio y enlázalo desde la portada de **[TSBuilder](https://github.com/mgea/TSBuilder)** para que se juegue directamente desde la web del proyecto.
   * **Opción B (Itch.io + Embed en `TSBuilder`):** Si el paquete web de Ren'Py supera los límites cómodos de GitHub, súbelo gratuitamente a **[Itch.io](https://itch.io/)** como proyecto HTML5 jugable en navegador e incrusta el *widget* (`<iframe>`) dentro de tu página en `TSBuilder`.

