# SHERPA PROGRAMING — Web

Web estática del box SHERPA (HTML + CSS + JS en línea, sin build).

## Archivos

- `index.html` — la web (≈80 KB, líneas muy largas). **Es el único archivo que se edita normalmente.**
- `aviso-legal.html`, `privacidad.html`, `cookies.html` — páginas legales.
- `assets/` — logos SVG/PNG y fotos de `coaches/`. No leer SVG/PNG salvo que se pida.
- `maquetas/` — maquetas antiguas de diseño (solo referencia). **No leer.**
- `PENDIENTES-SHERPA.pdf` — copia del `.md`. **No leer; usar `PENDIENTES-SHERPA.md`.**
- `scripts/` — scripts Python de un solo uso ya aplicados. No leer salvo que se pida.

## Mapa de `index.html` (por id; los números de línea cambian)

`<style>` principal arriba · `#top` (banner) · `#metodo` · `#servicios` · `#mama` · `#nutricion` · `#oncologico` · `#ninos-mayores` (`#ninos`, `#mayores`) · `#horarios` (con su `<style>` y `<script>`) · `#tarifas` · `#equipo` · `#faq` · `#contacto` · footer.

## Reglas para ahorrar contexto

1. **Nunca leer `index.html` entero.** Localizar primero con Grep (`<section id="faq"`, un texto, una clase) y leer solo ese tramo con `offset`/`limit`.
2. Para ver dónde empieza cada sección: `grep -n '<section' index.html`.
3. Tras un Edit no releer el archivo para comprobar.
4. Respuestas cortas; no pegar bloques grandes de HTML en el chat.
5. Commits en español, mensajes breves (estilo de `git log`).
