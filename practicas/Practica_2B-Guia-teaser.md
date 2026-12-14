---
title: Guía Diseño del Teaser
parent: P2 Teaser
nav_order: 1
layout: default
---

# Guía Práctica: Diseño UX/UI de un *Teaser* Promocional en Formato Móvil

*Recurso de apoyo para la Práctica 2B · Creatividad e Innovación Audiovisual-B* · 



## 1. Objetivo del *Teaser* Móvil en un Proyecto Transmedia

En una estrategia transmedia, el *teaser* móvil no es un simple cartel estático ni un resumen completo de la trama: es una **micro-experiencia interactiva de entrada diseñada para ser consumida en el teléfono en menos de 45 segundos, despertar intriga mediante lenguaje audiovisual e invitar al usuario a dar el salto hacia el relato jugable (**ArcWeave** / **Ren'Py**) y el universo completo (**GitHub Pages / `TSBuilder`**).

---

## 2. Reglas Básicas de Diseño y Composición para Móvil

Al diseñar en **Figma** o **Penpot** para dispositivos móviles (`390-844px` o `360-800px`, conviene respetar cuatro principios fundamentales:



### A. Retícula, Márgenes y Zona del Pulgar (*Thumb Zone*)

<img src="https://media.licdn.com/dms/image/v2/D5622AQH6DNu9lHe08w/feedshare-shrink_800/B56ZkTWvHsG4As-/0/1756966353734?e=2147483647&v=beta&t=d3OOybHiS7gHqd4x12X5MfgOXeNIbWNZzBPkK0jjNeg" style="zoom:33%;" />

* **Márgenes laterales seguros:** Deja un margen exterior (*padding*) de entre `16px` - `24px` a izquierda y derecha para que los textos y botones no toquen los bordes de la pantalla.
* **Separación entre bloques (*Spacing*):** Usa múltiplos de `8px`  (8, 16, 24, 32) para mantener un ritmo visual limpio y ordenado.
* **Zona cómoda del pulgar (*Thumb Zone*):** Sitúa los botones principales de acción (**CTA**) y las barras de navegación en el **tercio inferior de la pantalla** (los últimos `200-250px`), donde el usuario llega fácilmente sujetando el teléfono con una sola mano.
* **Área táctil mínima:** Ningún botón o enlace interactivo debe medir menos de `44x44px` (estándar de accesibilidad táctil móvil).
* **Recursos visuales de composición móvil:**
  * [Material Design 3 · Layout & Spacing](https://m3.material.io/foundations/layout/understanding-layout/overview) — Guías oficiales de retículas, márgenes y adaptabilidad en móvil.
  * [Apple Human Interface Guidelines · Layout](https://developer.apple.com/design/human-interface-guidelines/layout) — Referencia visual de zonas seguras (*Safe Areas*) y tamaños táctiles.

### B. Consistencia Visual (*UI Kit* Mínimo)

Para que las distintas pantallas parezcan parte de una misma aplicación y no diapositivas sueltas, define antes de empezar:

1. **Paleta de color 60-30-10:**
   * **60 % Color dominante (Fondo):** Tonos oscuros o neutros (ej. `#0F1115` o `#F8F9FA`) que den protagonismo a las ilustraciones y vídeos.
   * **30 % Color secundario (Superficies):** Para tarjetas, contenedores y barras de navegación (ej. `#1A1D24`).
   * **10 % Color de acento (Acción):** Un color vibrante y de alto contraste reservado **exclusivamente** para los botones **CTA** principales y elementos interactivos activos.

<img src="https://i.ytimg.com/vi/Yxbi0gaXmhM/sddefault.jpg?v=63552515" style="zoom:50%;" />



1. **Sistema tipográfico (máximo 2 fuentes):**
   * **Tipografía *Display* (Títulos):** Con personalidad acorde al género de la historia (mínimo `28px-36px`en el titular principal).
   * **Tipografía de lectura (*Sans-serif* limpia):** Muy legible en pantalla pequeña para sinopsis y botones `16px` para cuerpo de texto; nunca bajar de `12px` en etiquetas).
2. **Estilo de componentes uniforme:** Mantén exactamente el mismo radio de borde (ej. `12px` redondeado o `0px` recto tipo terminal), grosor de iconos y estilo de botones en todas las pantallas.

### C. Carga Cognitiva Mínima

* **Una idea por pantalla:** Evita muros de texto. Cada pantalla debe comunicar un mensaje concreto en **2 o 3 líneas máximo** (30–40 palabras).
* **Degradados de protección (*Scrim*):** Si colocas texto blanco encima de una ilustración o vídeo generado con **Google Flow**, añade siempre un rectángulo con degradado oscuro (`0%` arriba → `85%` abajo) entre la imagen y el texto para asegurar una lectura nítida.

---

## 3. Componentes Esenciales del *Teaser* (Ejemplos y Referencias Visuales)

Un prototipo móvil sólido debe integrar de forma coherente estos seis elementos clave:

| Elemento UI | Función en el *Teaser* | Buenas prácticas y recursos visuales en internet |
| :--- | :--- | :--- |
| **1. Logotipo e Identidad (*Brand Mark*)** | Da entidad propia al universo narrativo desde la primera pantalla. | Debe ser legible a tamaño reducido ($24\text{–}32\text{ px}$ de alto) en la cabecera o centrado en el *Hero*. Puede generarse con tipografía personalizada o asistentes vectoriales.<br>• [Logojoy / Looka](https://looka.com/) · [Recraft AI (Logos vectoriales)](https://www.recraft.ai/) · [Mobbin · Logos & Headers](https://mobbin.com/) |
| **2. Barra de Navegación (*Top / Bottom Bar* & *Stepper*)** | Ubica al usuario dentro de la experiencia y permite retroceder o ir a *About*. | **Superior (*Top Bar*):** Logo a la izquierda + indicador de progreso (`1/3` o puntos `● ○ ○`) + botón `About`.<br>**Inferior (*Bottom Bar*):** Opcional si hay 3–4 secciones fijas.<br>• [Material 3 · Navigation Bars](https://m3.material.io/components/navigation-bar/overview) · [UI Patterns · Navigation](https://ui-patterns.com/patterns/navigation) |
| **3. Sección *Hero* (Pantalla 1)** | Impacto inicial en 5 segundos: establece el tono visual y el gancho narrativo. | Arte clave o vídeo bucle vertical (*full-bleed*), titular potente, frase gancho (*hook*) de 1–2 líneas y **1 único botón CTA primario**.<br>• [Newform · 10 Hero Section Examples](https://app.newform.community/blog/hero-section-ui-design-examples-2026) · [Dribbble · Mobile Hero UI](https://dribbble.com/tags/mobile-hero) |
| **4. Botón *CTA* (*Call to Action*)** | Invita al usuario a avanzar o saltar a **ArcWeave** / **`TSBuilder`**. | **CTA Primario:** Botón sólido de color acento, altura $\ge 48\text{ px}$ y ancho destacado.<br>**CTA Secundario:** Botón contorno (*Ghost button*) para enlaces complementarios.<br>• [Tubik Studio · 8 Tips on CTA Design](https://tubikstudio.com/blog/8-solid-tips-on-cta-button-design/) · [Dribbble · Mobile CTA Button](https://dribbble.com/tags/cta-button) |
| **5. Tarjetas y Módulos (*Cards & Carousel*)** | Presentan personajes (*Character Sheet*), pistas o audios sin saturar. | En carruseles horizontales, deja asomar el $15\text{–}20\%$ de la siguiente tarjeta (*peek pattern*) para que el usuario sepa que puede deslizar.<br>• [Material 3 · Cards](https://m3.material.io/components/cards/overview) · [Mobbin · Mobile Cards](https://mobbin.com/) |
| **6. Animaciones y Transiciones (*Motion UI*)** | Aportan fluidez narrativa, sensación de "app real" y continuidad visual. | Usa transiciones suaves (*Dissolve* / *Slide*) entre pantallas y **Smart Animate** en Figma (o transiciones de estado en Penpot) para expandir tarjetas o animar botones.<br>• [Figma · Smart Animate Guide](https://help.figma.com/hc/en-us/articles/360039818874-Smart-animate-layers-between-frames) · [Penpot · Prototyping & Interactions](https://help.penpot.app/user-guide/prototyping/) · [LottieFiles · Animaciones UI gratuitas](https://lottiefiles.com/) |

---

## 4. Estructura Tipo Recomendada (4 Pantallas Interconectadas)

Puedes tomar este esquema base para montar tu prototipo en **Figma** o **Penpot**:



![](./imgs/wireframe1.jpeg)

Otra alternativa:

![](./imgs/wireframe2.jpeg)

### Ejemplos de Microcopy Efectivo para Botones *CTA*

* **En lugar de:** *"Siguiente"* o *"Enviar"* → **Usa:** *"Interceptar archivo"*, *"Conocer a [Personaje]"*, *"Explorar el caso"*.
* **En lugar de:** *"Link a ArcWeave"* → **Usa:** *"Jugar prólogo interactivo"*, *"Tomar tu primera decisión"*.
* **En lugar de:** *"Web"* → **Usa:** *"Explorar universo completo (`TSBuilder`)"*.
* 

## 5. Ejemplos y Casos de Estudio de Referencia

### Casos de Estudio UX/UI Móvil (Estructura y Proceso)
* **LogRocket — Casos de estudio de diseño UX/UI:** Recopilación comentada de ejemplos reales que muestran cómo pasar del problema y los *wireframes* de baja fidelidad a la interfaz final. [Ver casos en LogRocket](https://blog.logrocket.com/ux-design/ux-design-case-study-examples/)
* **UX Collective — Rediseño móvil de IMDb:** Ejemplo de jerarquía visual para tráilers, tarjetas de personajes y ubicación de botones CTA en pantalla móvil. [Leer en UX Collective](https://uxdesign.cc/imdb-app-redesign-a-ux-case-study-2d13d9299974)
* **UX Collective — Diseño de experiencia móvil para museos:** Muestra cómo articular una navegación guiada en 3 pasos combinando narrativa, audio y exploración visual. [Leer en UX Collective](https://uxdesign.cc/designing-a-museum-experience-ux-case-study-852c2b21520f)
* **Bootcamp / UX Collective — App de lectura y narrativa inmersiva:** Referencia clave sobre tipografía en móvil, modo oscuro narrativo y transiciones entre ilustración y texto. [Leer en Bootcamp](https://bootcamp.uxdesign.cc/ux-case-study-reimagining-the-digital-reading-experience-9e5a63803e84)

### Galerías de Inspiración UI Móvil Real
* **[Mobbin](https://mobbin.com/):** Biblioteca gigante de capturas reales de apps móviles clasificadas por componente (*Onboarding*, *Hero*, *Cards*, *Navigation*, *Buttons*).
* **[Dribbble · Mobile App Case Studies](https://dribbble.com/tags/mobile-app-case-study):** Referencias visuales de paletas oscuras, tipografía cinematográfica y microinteracciones.

---

## 6. Herramientas y Recursos Recomendados

* **Prototipado UI/UX y Animación:**
  * [**Figma**](https://www.figma.com/): Estándar de la industria para diseño de interfaces, transiciones *Smart Animate*, componentes reutilizables y vista previa en el teléfono con la app *Figma Mobile*.
  * [**Penpot**](https://penpot.app/): Plataforma de diseño y prototipado 100 % abierta (*Open Source*) basada en estándares web (SVG/CSS), con soporte de interacciones, transiciones y flujos navegables sin límites de proyectos.
  * [**LottieFiles**](https://lottiefiles.com/): Biblioteca de micro-animaciones vectoriales ligeras (iconos pulsantes, ondas de audio, flechas de deslizamiento) compatibles con Figma y web.
* **Asistentes IA para Bocetos e Interfaces:**
  * [**Uizard**](https://uizard.io/) / [**Galileo AI**](https://www.usegalileo.ai/): Generación rápida de *wireframes* y pantallas móviles editables a partir de descripciones de texto o bocetos dibujados a mano.
* **Bancos de Iconos y Tipografías Gratuitas:**
  * [**Lucide Icons**](https://lucide.dev/) / [**Phosphor Icons**](https://phosphoricons.com/): Familias de iconos vectoriales consistentes (disponibles como plugins en Figma y Penpot).
  * [**Google Fonts**](https://fonts.google.com/): Catálogo libre de tipografías optimizadas para pantallas digitales.
* **Verificación de Contraste y Accesibilidad:**
  * [**WebAIM Contrast Checker**](https://webaim.org/resources/contrastchecker/): Comprueba que el texto de tus botones CTA y sinopsis tenga suficiente contraste sobre el fondo (ratio mínimo recomendado `4.5:1`).







## 7. Checklist Rápida de Calidad antes de Entregar

- [ ] **Formato móvil real:** Las pantallas tienen proporción vertical ($9:16$) y se visualizan correctamente al abrir el enlace en un teléfono móvil.
- [ ] **Navegación sin callejones sin salida:** Todas las pantallas tienen botón de avance (**CTA**) y opción para volver atrás (`←`) o ir a la pantalla **About**.
- [ ] **Transiciones configuradas:** Las conexiones entre pantallas utilizan transiciones fluidas (*Dissolve*, *Slide* o *Smart Animate*) sin saltos bruscos.
- [ ] **Consistencia visual:** Se respetan los mismos colores, tipografías, logotipo y estilos de botones y tarjetas en todas las vistas.
- [ ] **Enlaces transmedia operativos:** Desde el prototipo se puede saltar directamente al diálogo jugable en **ArcWeave** y al catálogo del equipo en **GitHub Pages (`TSBuilder`)**.
- [ ] **Sección *About* incluida:** Constan los nombres del equipo, el propósito del proyecto y las herramientas de IA empleadas.