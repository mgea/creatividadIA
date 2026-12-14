---
title: Character Sheet
parent: P1 Creación Personaje
nav_order: 1
layout: default
---

# Guía Práctica: Diseño de Character Sheet y Consistencia Visual con IA

_Recurso de apoyo para la Práctica 1B · Creatividad e Innovación Audiovisual-B_ 



## 1. ¿Qué es un *Character Sheet*?

Un **Character Sheet** (hoja de personaje o *model sheet*) es un documento visual de referencia utilizado en animación, videojuegos, cómic y producción transmedia que muestra la apariencia completa y detallada de un personaje desde distintos ángulos y estados emocionales.

Su función principal es actuar como **biblia visual** para que el personaje mantenga exactamente las mismas proporciones, rasgos faciales, peinado, paleta de colores y vestuario a lo largo de todas las escenas, vídeos (como los generados en **Google Flow**) y pantallas de la historia interactiva (como los *sprites* de **Ren'Py** o **Twine**).

### Elementos habituales de una hoja de personaje
* **Vistas ortogonales (*Turnaround*):** Cuerpo entero de frente (*front view*), perfil (*side view*) y espalda (*back view*) en pose neutra (pose en T o pose A).
* **Expresiones faciales (*Expression Sheet*):** Primeros planos del rostro mostrando emociones clave (alegría, enfado, sorpresa, duda, tristeza) útiles como *sprites* de diálogo.
* **Detalles de vestuario y accesorios (*Callouts*):** Despiece de objetos característicos (mochilas, gafas, emblemas, calzado o herramientas) y paleta cromática de referencia.

<img src="https://storage.googleapis.com/litmemo-public-static/blog/en/manga-character-sheet-example.svg" style="zoom:33%;" />



## 2. Cómo Generar un *Character Sheet* Paso a Paso

1. **Definir la identidad antes de generar:** Redacta primero una descripción física cerrada (edad aproximada, complexión, corte y color de pelo, rasgos distintivos como cicatrices o gafas, y 3 prendas clave con colores fijos).
2. **Establecer un estilo artístico único:** Elige un lenguaje visual concreto (ej. *2D cel-shaded anime*, *cómic europeo línea clara*, *ilustración digital semi-realista*, *arte conceptual estilo Pixar*) y mantenlo invariable en todos los *prompts*.
3. **Generar la hoja maestra en formato panorámico (16:9):** Solicita varias vistas sobre un **fondo blanco o gris neutro uniforme** para evitar que el modelo añada paisajes que distorsionen las proporciones del personaje.
4. **Recortar y reutilizar como imagen de referencia (*Image-to-Image*):** Una vez aprobada la hoja maestra, recorta la vista frontal y el rostro para usarlos como imagen guía en escenas nuevas, vídeos o expresiones adicionales.

### Plantilla de *Prompt* Base (en inglés para mayor precisión)
```text
Character design reference sheet of [edad, género y complexión], 
[rasgos faciales y peinado exacto], wearing [prenda superior, prenda inferior, 
calzado y accesorios con colores específicos]. 
Multiple views: full body front view, side profile view, back view, 
and three close-up facial expressions (happy, angry, surprised). 
Clean solid white background, [estilo artístico], 
flat even studio lighting, high detail, consistent proportions --ar 16:9
```





## 3. Herramientas Recomendadas (Gratuitas sin Registro y *Freemium*)

### A. Completamente gratuitas, ilimitadas y sin registro

Ideales para experimentar rápidamente en el aula sin crear cuentas ni consumir créditos:

- **[Perchance AI Character Generator](https://perchance.org/ai-character-generator):** Totalmente gratuito, no pide crear cuenta, no tiene límite diario ni marcas de agua. Solo tienes que añadir en la descripción términos como `"character reference sheet, front view, side view, back view, white background"` y elegir el estilo artístico en el desplegable.
- **[Bylo.ai Character Sheet Generator](https://bylo.ai/features/ai-character-sheet-generator):** Funciona directamente desde el navegador sin registro previo y permite generar vistas múltiples (frente, perfil, espalda y expresiones) a partir de texto o subiendo una imagen base.

### B. Herramientas *Freemium* (con cuotas diarias gratuitas y alto control)

Recomendadas cuando ya tienes una imagen base y necesitas mantener el mismo rostro en nuevas poses o escenas:

| Herramienta              | Ventaja principal para personajes                            | Modelo de acceso           | Enlace                                                       |
| ------------------------ | ------------------------------------------------------------ | -------------------------- | ------------------------------------------------------------ |
| **Whisk (Google Labs)**  | Permite combinar por separado imágenes de **Sujeto + Escena + Estilo** para colocar a tu personaje en distintos entornos sin perder su identidad. (Google Flow) | Gratuito con cuenta Google | [labs.google/fx/tools/whisk](https://labs.google/fx/tools/whisk) |
| **Gemini / Nano Banana** | Excelente comprensión de instrucciones en español y edición conversacional (*"mantén al mismo personaje pero cámbialo de pose"*). | Gratuito con cuenta Google | [gemini.google.com](https://gemini.google.com/)              |
| **Krea AI**              | Generación en tiempo real y herramientas de mejora (*upscaling*) y consistencia de estilo. | Plan gratuito diario       | [krea.ai](https://www.krea.ai/)                              |
| **Leonardo.ai**          | Incluye funciones específicas de *Character Reference* y entrenamiento rápido de estilo sobre modelos propios. | Créditos gratuitos diarios | [leonardo.ai](https://leonardo.ai/)                          |
| **Recraft AI**           | Muy útil para diseño vectorial, ilustraciones limpias y mantener una paleta de colores exacta entre distintas imágenes. | Plan gratuito diario       | [recraft.ai](https://www.recraft.ai/)                        |





## 4. Trucos Clave para Crear Contenido Consistente

Lograr que un personaje parezca la misma persona en distintas escenas es uno de los mayores retos de la IA generativa. Aplica estas técnicas:

1. **Crea un "Bloque de Identidad" fijo (Ancla textual):** Guarda en un documento un párrafo exacto que describa siempre igual los rasgos invariables del personaje (ej. *"22-year-old woman with short messy copper hair, round silver glasses, freckles, wearing an oversized mustard yellow raincoat and dark cargo pants"*) y **copia y pega ese bloque idéntico** al inicio de cada nuevo *prompt*, cambiando únicamente la acción o el escenario.

   

2. **Usa rasgos visuales distintivos ("Ganchos de memoria"):** Los modelos mantienen mucho mejor la coherencia si el personaje tiene 2 o 3 elementos muy reconocibles: un color de pelo concreto, unas gafas específicas, una bufanda roja, un parche o una chaqueta con un símbolo particular.

   

3. **Flujo *Image-to-Image* (Imagen como referencia):** En lugar de generar cada escena solo desde texto, sube siempre la vista frontal de tu *Character Sheet* como imagen de referencia en **Whisk**, **Bylo.ai**, **Gemini** o **Google Flow** antes de pedir una nueva acción o movimiento.

   

4. **Fija la semilla (*Seed*) cuando la herramienta lo permita:** En plataformas como Perchance o Leonardo, copiar el número de *seed* de una generación exitosa y variar ligeramente el texto permite obtener expresiones distintas conservando la misma estructura facial.

   

5. **Genera expresiones por separado sobre fondo limpio para Ren'Py / Twine:** Si vas a usar el personaje en una novela visual (Práctica 3B), pide primeros planos de cintura para arriba (*bust-up portrait*) con fondo blanco liso y elimina el fondo con herramientas gratuitas como **[suspicious link removed]** o **[Adobe Express](https://www.adobe.com/express/feature/image/remove-background)** para obtener archivos `.png` transparentes listos para programar.

   

6. **Curación y retoque final humano:** Si en una hoja de personaje 3 de las 4 vistas son perfectas pero una mano o un detalle del color falla, utiliza edición local (*inpainting* en Krea/Canva) o un editor gráfico (Photopea, GIMP o Photoshop) para corregir el detalle en lugar de descartar toda la imagen.



## 5. Ejemplo de character-sheet 

Creación de personaje en Google Flow: Rogelio ``Rogelio el ermitaño, aspecto rudo, mal humor, siempre enfadado, no le gusta hablar con gente desconocida, guarda un secreto``

![Rogelio1](./imgs/Rogelio1.png)

Creación del cuerpo: ``ropa desgastada, gabardina, aspecto sucio colores oscuros, gorro polar, botas montaña``

![Rogelio2](./imgs/Rogelio2.png)



Movie: ``giro 360ª sobre personaje, mueve lentamente la cabeza buscando la cámara``

![Rogelio-movie](./imgs/Rogelio-movie.png)



​              ![Rogelio_Girar_alrededor_de_personaje_cabeza](./imgs/Rogelio_Girar_alrededor_de_personaje_cabeza.gif) ![Rogelio-Camera_orbits_character_looking](./imgs/Rogelio-Camera_orbits_character_looking.gif)

Contenido multimedia en [google flow](https://flow.google.com/project/66f6474a-9445-4c3e-9921-db62b0ab2376)

![Rogelio-all](./imgs/Rogelio-all.png)



