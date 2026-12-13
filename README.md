# CV / Portafolio — Gonzalo Laprovitera

Portafolio-CV interactivo de un solo archivo HTML, sin build ni dependencias de npm. Pensado para geólogos / perfiles técnicos que quieran algo fácil de clonar, personalizar y publicar en minutos.

🔗 Versión en vivo: https://cvportfoliolaprovitera.netlify.app/

## Qué tiene

- Diseño con identidad propia (metáfora de "registro estratigráfico" / pozo), tipografías Newsreader + Inter + IBM Plex Mono.
- Tema claro / oscuro con toggle, persistido en `localStorage` y que respeta `prefers-color-scheme` si no elegiste nada.
- Modo "Editar" integrado: tocás el sitio directamente en el navegador (sin código) y los cambios se guardan en el `localStorage` de ese navegador.
- Exportar / importar los datos como JSON, y exportar el HTML final ya con tus cambios "horneados" adentro, listo para publicar.
- Botón de descarga de CV en PDF, embebido en el propio HTML (no depende de un archivo aparte).
- Responsive, sin frameworks ni librerías externas (salvo las fuentes de Google Fonts).

## Cómo usarlo para tu propio CV

1. **Usá este repo como template** (botón "Use this template" en GitHub) o cloná/forkeá el repositorio.
2. Abrí `index.html` en el navegador.
3. Click en **"✎ Editar"** (abajo a la derecha) para tocar los textos directamente sobre la página — nombre, rol, contacto, experiencia, proyectos, competencias, formación. Los cambios quedan guardados en el `localStorage` de tu navegador mientras los vas probando.
4. Cuando estés conforme, click en **"⇩ Descargar HTML actualizado"** (arriba, en la barra que aparece en modo edición). Eso te descarga un `index.html` nuevo con tus datos ya adentro del código (no depende más del `localStorage`).
5. Reemplazá el `index.html` del repo por ese archivo descargado.

También podés editar el contenido "a mano", directamente en el código: buscá el bloque `const defaultState = { ... }` dentro del `<script>` al final del archivo — ahí están los arrays de `experiencia`, `proyectos` y `formacion`, y los campos de texto sueltos (nombre, rol, perfil, etc.) están marcados con el atributo `data-field` en el HTML.

## Cómo publicarlo

- **Netlify (recomendado):** conectá el repo de GitHub a Netlify (Add new site → Import an existing project) para que cada push a `main` dispare un deploy automático. También podés arrastrar el `index.html` directamente a [app.netlify.com/drop](https://app.netlify.com/drop) si no querés conectar Git.
- **Cualquier hosting estático** funciona igual (GitHub Pages, Vercel, Cloudflare Pages, etc.), porque es un solo archivo HTML autocontenido.

## El CV en PDF

El botón "⇩ CV (PDF)" descarga un PDF embebido como `data:` URI dentro del propio HTML (no es un archivo separado). Si cambiás el contenido del sitio, ese PDF **no se regenera solo** — hay que generar uno nuevo a partir de los mismos datos e insertarlo de nuevo en el botón. Si no vas a usar esta función, podés borrar el botón y el link sin que afecte el resto del sitio.

## Licencia

MIT — ver [LICENSE](./LICENSE). Usalo, modificalo y publicalo como tuyo sin pedir permiso; mencionar de dónde salió es un gesto lindo pero no una obligación.
