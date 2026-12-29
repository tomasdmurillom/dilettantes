# Web de Dilettantes

Sitio público: https://dilettantes.netlify.app
Cada cambio en la rama `main` se publica solo en Netlify, en uno o dos minutos. No hay compilación: son archivos HTML estáticos.

## Qué carpeta le toca a cada proyecto

| Proyecto | Carpeta | Dirección |
|---|---|---|
| Partita | `partita/`, `manual-spoonish/`, `manual-trocha/` | `/partita/` |
| Libretto | `libretto/` | `/libretto/` |
| Terra Tyba | `terra-tyba/` | `/terra-tyba/` |
| MaryVela | `maryvela/` | `/maryvela/` |
| Página general (desde cualquier proyecto, si Tomás lo pide) | `index.html` de la raíz | `/` |

Compartido por todas: `assets/img/` (logos), `assets/paso.js` (transiciones), favicons, `sitemap.xml`, `robots.txt`.

## Reglas

- Trabaja en español. Empieza siempre por la última versión de `main`, nunca desde un artifact o un zip viejo.
- Edita solo la carpeta de la línea que corresponde. No toques las de otras líneas sin que Tomás lo pida.
- No cambies logos, nombres de marca ni `assets/paso.js` sin que lo pida.
- No inventes productos, precios ni fechas. Tono cálido, culto y curioso.
- Todo texto va en español con su inglés en `data-en` (atributos: `data-en-placeholder`, `data-en-aria-label`, etc.).
- Muestra cómo queda antes de publicar. Con el visto bueno, súbelo a `main`.

## Dónde está cada cosa

- Las secciones de una página son `<div class="page" id="p-...">` y se abren con `#...`.
- Tarjetas de las líneas en el inicio: `index.html`, sección `lineas`.
- Novedades: filas `<details class="fila" data-l="...">` dentro de `p-novedades`. Las de Partita están repetidas en `index.html` y `partita/index.html`: actualiza ambas. El inicio de cada página muestra además las últimas.
- Estados ("En desarrollo", "Próximamente"): en la página de la línea y en su tarjeta del inicio.

## Cuidado

- Los nombres de archivo van en minúsculas: el servidor distingue mayúsculas.
- No quites `data-netlify="true"`, `name` ni el campo oculto `web` de los formularios: así llegan los correos a Netlify.
- No quites la etiqueta `google-site-verification` de `index.html`.
- No vuelvas a subir carpetas arrastrándolas a Netlify: reemplazaría el sitio con una versión vieja.
- Este repositorio es público: no guardes claves, datos personales, borradores ni material inédito.
