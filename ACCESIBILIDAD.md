# Mini-checklist de accesibilidad aplicada

Anexo interno del rediseño (Unidad 6 — Accesibilidad y Usabilidad).

1. **Contraste de color.** Texto principal ≈16:1, acentos de color (cian, verde, naranja) ≥8:1 sobre el fondo oscuro. Todos superan el mínimo WCAG AA (4.5:1) para texto normal.
2. **Tipografía legible.** Tamaño base de 1rem con interlineado de 1.7, y jerarquía tipográfica clara entre `h1`–`h4`.
3. **Etiquetas HTML5 semánticas.** Se mantienen `<header>`, `<nav>`, `<main>` (uno por página), `<section>`, `<article>` y `<footer>` en las 7 páginas.
4. **Texto alternativo en imágenes.** Todas las etiquetas `<img>` incluyen `alt` descriptivo (verificado automáticamente, 0 faltantes).
5. **Estados visibles de foco.** Anillo de foco de alto contraste (`outline` amarillo) en enlaces, botones, campos de formulario y acordeón, visible con navegación por teclado (`:focus-visible`).
6. **Enlace "Saltar al contenido principal".** Presente al inicio de cada página para omitir la barra de navegación.
7. **Formularios accesibles.** Cada `<input>`/`<select>`/`<textarea>` tiene un `<label for>` asociado y los campos obligatorios están marcados.
8. **Navegación responsive y con `aria-current`.** El enlace de la página activa en la barra de navegación usa `aria-current="page"` para lectores de pantalla, y el menú colapsa en móvil con `navbar-toggler`.
