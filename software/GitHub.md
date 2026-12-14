---
title: Seminario GitHub
parent: Software
nav_order: 1
layout: home
---

# Guía de Prácticas: GitHub y Control de Versiones Colaborativo
**Referencia:** Seminario de GitHub: Creación mediante *CrowdSourcing* usando Sistema de Control de Versiones ([Miguel Gea](https://github.com/mgea/CRIAV/), Dpt. Lenguajes y Sistemas Informáticos, Universidad de Granada, 2026).

<img src="https://img-c.udemycdn.com/course/480x270/3856340_b8a7_2.jpg?w=3840&q=75" alt="github logo" style="zoom:30%;" />



## 1. ¿Qué es GitHub y por qué usarlo en las prácticas?

[GitHub](https://github.com/) (lanzado en 2008) es una plataforma web basada en **Git** que funciona como un **Sistema de Control de Versiones (VCS)** distribuido. Aunque nació para el desarrollo de software *Open Source*, su estructura resulta ideal para la [escritura creativa colaborativa](https://medium.com/new-media-art-science/open-source-literature-in-the-wild-b2ab54aef69) y la producción de proyectos multimedia bajo una [filosofía de *crowdsourcing*](https://www.goodrebels.com/why-crowdsourcing-should-be-part-of-your-creative-strategy/).

Un Sistema de Control de Versiones permite:
* **Historial y restauración:** Gestionar documentos a lo largo del tiempo, crear copias de seguridad y deshacer cambios volviendo a versiones anteriores.
* **Trabajo distribuido en equipo:** Sincronizar versiones entre varios integrantes sin sobrescribir el trabajo ajeno.
* **Trazabilidad y autoría:** Registrar exactamente qué usuario realizó cada cambio y en qué momento.
* **Gestión integral del proyecto:** Planificar tareas, abrir debates, documentar y publicar resultados en web.



![modelos flujo](https://miro.medium.com/v2/resize:fit:1276/format:webp/1*j2wUN8urKVTkJ5dWb_v83w.jpeg)

## 2. Glosario de Conceptos Clave

Para trabajar en GitHub es imprescindible dominar su terminología básica (consulta también el [Glosario oficial de GitHub](https://docs.github.com/es/get-started/learning-about-github/github-glossary)):

| Concepto | Definición y función en el flujo de trabajo |
| :--- | :--- |
| **Repositorio (*Repository*)** | Es la "carpeta" principal del proyecto en la nube. Aloja todos los archivos (código, textos, imágenes), la documentación y el historial completo de revisiones. Puede ser público o privado. |
| **Rama (*Branch*)** | Línea independiente de desarrollo dentro de un repositorio. Por defecto existe una rama principal (`main` o `master`) con la versión estable, y se pueden crear ramas paralelas (`features`) para probar cambios sin alterar el proyecto principal. |
| **Fork (Bifurcación)** | Copia completa de un repositorio ajeno que se crea dentro de **tu propia cuenta de GitHub**. Mantiene un vínculo con el repositorio original, permitiéndote experimentar libremente y enviar mejoras después. |
| **Clone (Clonación)** | Descarga de una copia exacta del repositorio remoto desde GitHub a **tu ordenador local** para editar los archivos cómodamente desde tu equipo y sincronizarlos después. |
| **Commit (Confirmación)** | Equivale a "guardar una revisión". Registra un conjunto de cambios individuales en uno o varios archivos asignándoles un identificador único (ID), autor y fecha. Siempre debe ir acompañado de un mensaje breve que describa qué se ha modificado. |
| **Push / Pull** | **Push** envía tus *commits* locales hacia el repositorio remoto en GitHub. **Pull** descarga y actualiza en tu copia los cambios que otros compañeros hayan subido al repositorio remoto. |
| **Pull Request (PR)** | Petición formal que envías al propietario del repositorio original (o de la rama principal) para que revise los cambios que has hecho en tu *fork* o rama y los integre. Incluye su propio foro de discusión. |
| **Merge (Fusión)** | Acción de aceptar e integrar los cambios propuestos en un *Pull Request* dentro de la rama principal (`master`/`main`). |
| **Collaborator vs. Contributor** | Un **Collaborator** tiene permisos directos de lectura y escritura concedidos por el dueño del repositorio (*Settings -> Collaborators*). Un **Contributor** es alguien externo que aporta mejoras mediante *Pull Requests* sin tener permisos directos de escritura. |
| **Issues** | Tablón de incidencias, sugerencias o ideas pendientes por resolver dentro del proyecto. Permiten etiquetar tareas y mantener debates organizados. |
| **Projects (Kanban)** | Herramienta visual asociada al repositorio para organizar hitos mediante tableros de tarjetas tipo Kanban (*To Do / En progreso / Hecho*). |
| **Wiki** | Espacio dedicado a la documentación extensa y colaborativa del proyecto. |
| **GitHub Pages** | Servicio gratuito que convierte un repositorio HTML/Markdown en un sitio web publicado (`usuario.github.io` o desde la carpeta `/docs`), con un límite de 1 GB de almacenamiento y 100 GB/mes de ancho de banda ([documentación oficial](https://pages.github.com/)). |



## 3. Flujo de Trabajo Colaborativo (*Forking Workflow*)

El modelo habitual en las prácticas de la asignatura sigue el esquema **Forking Workflow** (partir de un repositorio base del profesor o de un equipo y aportar contenido):

1. **Crear cuenta y acceder:** Regístrate en [GitHub](https://github.com/join) y localiza el repositorio base de la práctica (por ejemplo, [mgea/CRIAV](https://github.com/mgea/CRIAV/) o [mgea/storytelling](https://github.com/mgea/storytelling)).
2. **Hacer un Fork:** Pulsa el botón **Fork** (arriba a la derecha) para generar una copia del proyecto en tu propio perfil de usuario.
3. **Crear o seleccionar una rama (*Branch*):** Trabaja sobre una rama específica (ej. `patch-1` o `entrega-equipo`) para mantener ordenada tu propuesta sin alterar la rama principal.
4. **Editar y hacer Commit:**
   * Puedes editar o subir archivos directamente desde la interfaz web de GitHub, o bien clonar el repositorio en tu ordenador usando [GitHub Desktop](https://desktop.github.com/) y sincronizar mediante *Commit* y *Push*.
   * Todo repositorio debe incluir dos archivos clave en su raíz: `README.md` (portada y explicación del proyecto) y `LICENSE` (licencia de uso, como Creative Commons o MIT).
5. **Enviar un Pull Request (PR):** Cuando tu parte esté lista, pulsa **New pull request** para solicitar al administrador del repositorio original que revise y fusione (*merge*) tus aportaciones en el proyecto común.
6. **Planificar tareas:** Utiliza la pestaña **Projects** para repartir el trabajo del grupo en columnas Kanban (*To Do*, *In Progress*, *Done*).



<img src="https://i.sstatic.net/nY5SH.png" alt="flujos" style="zoom:75%;" /><img src="https://i.sstatic.net/BtQcK.png" alt="flujo2" style="zoom:75%;" />

## 4. Documentación en Markdown (`.md`)

**Markdown** es un lenguaje de marcado ligero que permite dar formato a textos planos (como el `README.md` o las fichas de proyecto) de forma mucho más sencilla que HTML, pero renderizándose con una apariencia web limpia. GitHub incluye un editor y previsualizador nativo para archivos `.md`.

### Sintaxis esencial (Chuleta rápida)

```markdown
# Título principal (H1)
## Subtítulo (H2)
### Apartado (H3)

*Texto en cursiva* o _cursiva_
**Texto en negrita** o __negrita__

* Elemento de lista desordenada
* Otro elemento
  * Subelemento

1. Primer paso ordenado
2. Segundo paso ordenado

- [x] Tarea completada (Task list)
- [ ] Tarea pendiente

[Texto del enlace](https://github.com/)
![Texto alternativo de la imagen](https://url-de-la-imagen.png)

> Cita textual o bloque destacado.

| Columna 1 | Columna 2 |
| :--- | :--- |
| Celda 1 | Celda 2 |
```



## 5. Tutorial Paso a Paso: Crear un Repositorio y Publicarlo en GitHub Pages

### A: Cómo crear un repositorio nuevo desde cero

1. **Inicia sesión** en tu cuenta de [GitHub](https://github.com/).
2. Haz clic en el botón verde **New** (en el panel izquierdo de repositorios) o entra directamente en [github.com/new](https://github.com/new).
3. **Configura los datos básicos del repositorio:**
   - **Repository name:** Escribe un nombre corto, sin espacios ni tildes (por ejemplo, `mi-proyecto-criav` o `username.github.io` si quieres que sea tu web principal de usuario).
   - **Description (opcional):** Añade una breve descripción de la práctica o proyecto.
   - **Visibilidad:** Selecciona **Public** (público) para que el profesor, tus compañeros y GitHub Pages puedan visualizarlo gratuitamente.
4. **Inicializa el repositorio:**
   - Marca la casilla **Add a README file** para crear automáticamente el archivo `README.md` inicial.
   - *(Opcional)* En **Choose a license**, selecciona una licencia abierta (por ejemplo, *MIT License* o *Creative Commons*).
5. Pulsa el botón verde **Create repository**.
6. **Añade tus archivos:**
   - En la pestaña **Code**, pulsa **Add file -> Create new file** para redactar un archivo directamente en la web (como `index.html` o `memoria.md`), o bien **Upload files** para subir archivos desde tu ordenador.
   - Al terminar, escribe un mensaje descriptivo en el cuadro **Commit changes** (ej. *"Subida de versión inicial"*) y pulsa **Commit changes**.



### B - Crear un repositorio de equipo a partir de una plantilla (*Fork* independiente + Colaboradores) 

Vamos a bifurcar (***fork***) un repositorio plantilla para independizarse del original y, a partir de ahí, trabajar como un equipo centralizado donde todos los colaboradores (***Collaborators***) tienen permisos de escritura directos sobre una misma rama compartida.

1. **Crear cuenta y localizar el repositorio base:** Regístrate en [GitHub](https://github.com/join) y accede al repositorio que servirá de punto de partida (por ejemplo [mgea/my_storytelling](https://github.com/mgea/my_storytelling).

1. **Hacer un Fork (Copia independiente del equipo):** El **coordinador** del grupo pulsa el botón **Fork** (arriba a la derecha) para duplicar el repositorio en su cuenta (`coordinador/nombre-proyecto`). A partir de este momento, este repositorio funciona de manera autónoma respecto al original.
2. **Invitar a los miembros del equipo (*Collaborators*):**
   * Para que el resto del grupo pueda editar directamente sin necesidad de hacer nuevos *forks*, el creador del *fork* entra en **Settings -> Collaborators** (en el menú lateral bajo *Access*).
   * Pulsa **Add people**, busca a cada compañero por su nombre de usuario o correo de GitHub y envía la invitación. Una vez aceptada, todos tendrán permisos de lectura y escritura.
3. **Editar y hacer Commit:**
   * Puedes editar o subir archivos directamente desde la interfaz web de GitHub, o bien clonar el repositorio en tu ordenador usando [GitHub Desktop](https://desktop.github.com/) y sincronizar mediante *Commit* y *Push*.
   * Todo repositorio debe incluir dos archivos clave en su raíz: `README.md` (portada y explicación del proyecto) y `LICENSE` (licencia de uso, como Creative Commons o MIT).
4. **Enviar un Pull Request (PR):** Cuando tu parte esté lista, pulsa **New pull request** para solicitar al administrador del repositorio original que revise y fusione (*merge*) tus aportaciones en el proyecto común.
5. **Planificar tareas:** Utiliza la pestaña **Projects** para repartir el trabajo del grupo en columnas Kanban (*To Do*, *In Progress*, *Done*).

(Nota práctica: Si varios miembros van a editar **el mismo archivo al mismo tiempo** dentro de esa rama, conviene que hagan primero **Pull** antes de empezar a editar y **Push** al terminar, o bien que cada uno edite archivos distintos para evitar conflictos de fusión).





![clonar](./imgs/github-myStorytelling.png)

### C: Cómo convertir el repositorio en una web con GitHub Pages

[GitHub Pages](https://pages.github.com/) permite alojar páginas estáticas (`HTML`, `CSS`, `JS` o `Markdown`) de forma gratuita (con un límite de 1 GB de tamaño y 100 GB/mes de transferencia). Existen tres formas habituales de activarlo:

1. **Asegúrate de tener un archivo de inicio:** En la raíz de tu repositorio (o dentro de una carpeta llamada `/docs`) debe existir un archivo llamado `index.html` (o `README.md`) que actuará como portada de la web.
2. **Accede a la configuración:** Dentro de tu repositorio en GitHub, haz clic en la pestaña superior **Settings** (Configuración).
3. **Abre el apartado Pages:** En el menú lateral izquierdo, entra en la sección **Pages** (dentro del bloque *Code and automation*).
4. **Selecciona la fuente de publicación (*Build and deployment*):**
   - En **Source**, deja seleccionada la opción **Deploy from a branch**.
   - En **Branch**, elige la rama que contiene tu web (normalmente `main` o `master`, o bien una rama específica `gh-pages`) y selecciona la carpeta:
     - `/ (root)` si tu `index.html` está en la carpeta raíz del repositorio.
     - `/docs` si has guardado los archivos de la web dentro de esa subcarpeta.
   - Pulsa el botón **Save**.
5. **Obtén la URL pública:** Espera entre 1 y 2 minutos y recarga la página de **Settings -> Pages**. Aparecerá un recuadro superior con el mensaje *"Your site is live at..."* y el enlace público de tu web (con el formato `https://tu-usuario.github.io/nombre-repositorio/`).





## 6. Referencias, Documentación Oficial y Manuales

### Herramientas de apoyo recomendadas

- **[GitHub Desktop](https://desktop.github.com/):** Aplicación oficial para Windows y macOS que permite clonar repositorios, visualizar cambios y hacer *commits* sin usar la terminal de comandos.
- **[StackEdit](https://stackedit.io/):** Editor de Markdown online en el navegador con vista previa en tiempo real.
- **[HackMD](https://hackmd.io/):** Plataforma de escritura colaborativa en Markdown en tiempo real (ideal para redactar guiones o memorias en equipo).
- **[Marp](https://marp.app/):** Herramienta para crear presentaciones de diapositivas directamente escribiendo en Markdown.

### Documentación oficial de GitHub y Markdown

- **GitHub Docs — Inicio rápido:** [Guía oficial Hello World](https://docs.github.com/es/get-started/start-your-journey/hello-world) (flujo básico de repositorios, ramas y *Pull Requests*).
- **GitHub Docs — Glosario:** [Glosario oficial de GitHub](https://docs.github.com/es/get-started/learning-about-github/github-glossary).
- **GitHub Pages:** [Sitio oficial de GitHub Pages](https://pages.github.com/) y [Guía de configuración](https://docs.github.com/es/pages/getting-started-with-github-pages/about-github-pages).
- **Guías de Markdown:**
  - [Mastering Markdown — Guía oficial en GitHub](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
  - [The Markdown Guide](https://www.markdownguide.org/) (manual completo de referencia)
  - [Sintaxis Markdown en español](https://markdown.es/sintaxis-markdown/)
  - [Chuleta de Emojis en GitHub](https://github.com/ikatyang/emoji-cheat-sheet)

### Bibliografía y artículos divulgativos

- **Bell, P., & Beer, B.** (2015). *Introducing GitHub: A Non-Technical Guide*. O'Reilly Media.
- **Good Rebels:** [Why crowdsourcing should be part of your creative strategy](https://www.goodrebels.com/why-crowdsourcing-should-be-part-of-your-creative-strategy/).
- **Martínez Ortiz, I.** [Taller de Git y GitHub desde cero](https://www.lawebdelprogramador.com/pdf/6885-Taller-de-Git-y-GitHub-desde-cero.html). Universidad Complutense de Madrid (UCM).
- **Open Source Literature:** [Open Source Literature in the Wild](https://medium.com/new-media-art-science/open-source-literature-in-the-wild-b2ab54aef69).
- **SlideShare (Pikicast):** [Git Tutorial — Flujos de trabajo colaborativo](https://es.slideshare.net/psquy/git-tutorial-50870667).
- **Xataka:** [Cómo y por qué se está usando GitHub más allá del software](https://www.xataka.com/makers/como-y-por-que-se-esta-usando-github-mas-alla-del-software).