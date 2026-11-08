# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# cv-web

Web del CV de David Correa (ES/EN), estática, sin dependencias ni compilación, publicada en GitHub Pages:
https://dcorreaalgaba-droid.github.io/cv-web/. El CV en PDF, la web y LinkedIn se mantienen **unificados**: el
mismo dato con la misma redacción en los tres sitios.

## Reglas que no se rompen

- **El repo y la web son públicos** (a diferencia del resto de proyectos). No subas nada que no esté ya en el CV:
  ni teléfono, ni dirección (solo «Madrid»), ni DNI, fechas de nacimiento, salarios o datos de terceros. El
  teléfono queda fuera de la web y de los PDF a propósito.
- **Un push a `main` publica la web** al momento (Pages sirve `main`, carpeta raíz, modo *legacy* sin Actions).
  Pregunta antes de cada push, aunque sea un cambio pequeño.
- **Si cambia un dato, cámbialo en los tres sitios**: `content.js` (ES y EN), los PDF (`scripts/build-cv.sh`) y
  LinkedIn. LinkedIn lo edita el usuario; recuérdale qué texto poner (funciones cortas, una línea, en inglés) y que
  no active el aviso a sus contactos.
- El correo va partido en `content.js` (`email: [usuario, dominio]`) y se une en el navegador para frenar el spam:
  no lo escribas entero en el HTML ni en el JSON-LD.
- La foto se cambia **a mano**: sustituye `assets/foto.jpg` con el mismo nombre y regenera `assets/og.jpg`
  (1200×630, la imagen al compartir). No se puede enlazar la de LinkedIn: sus URL de imagen caducan.
- **Dominio propio aparcado**: no lo propongas. Si el usuario lo retoma, cambia la URL de `canonical`, `og:url`,
  `og:image` y del JSON-LD (`url`, `image`) en `index.html`.

## Estructura

```text
index.html          esqueleto: metadatos para buscadores y redes (canonical, Open Graph, JSON-LD Person) y <noscript>
content.js          TODO el texto (window.CV): datos comunes, logos y los bloques es/en con la misma estructura
main.js             pinta la página desde window.CV; idioma = localStorage «cv-lang» o el del navegador
styles.css          estilos; paleta de exusrenewables.com; @media print → A4 a una hoja (es lo que sale en los PDF)
scripts/build-cv.sh regenera assets/David_Correa_CV_{ES,EN}.pdf con Chrome headless (requiere Google Chrome)
assets/             foto.jpg, og.jpg, los dos PDF que descarga el botón y logos/*.jpg
```

- Cada texto existe en `es` y `en`: si tocas uno, toca el otro.
- `pending: true` en un elemento de `content.js` muestra la marca «Por completar»; quítala cuando el dato sea
  definitivo.
- Logos: el nombre que aparece en la web se asocia en `logos` a archivos de `assets/logos/` (`.jpg`), con su nombre
  y web en `logoInfo`; los apaisados van en `wideLogos`. Sin logo se muestran las iniciales.
- `index.html` repite a mano algunos datos fuera de `content.js` (`<title>`, descripciones, Open Graph, JSON-LD,
  `<noscript>`): si cambia el puesto, la empresa o el titular, actualízalos también.

## Cómo se trabaja

1. Cambia el texto en `content.js` (o el diseño en `styles.css`/`main.js`).
2. `scripts/build-cv.sh` para regenerar los PDF; deben seguir cabiendo en **una hoja** cada uno.
3. Copia los PDF a `~/Downloads/David_Correa_CV_<MM.AAAA>_{ES,EN}.pdf` para que el usuario los tenga a mano.
4. Comprueba en local (abajo), commit en español y pregunta antes del push.

## Verificación

```bash
python3 -m http.server 8000 --bind 127.0.0.1    # http://localhost:8000; mira ES y EN (botón de idioma), móvil y escritorio
scripts/build-cv.sh
for f in assets/David_Correa_CV_*.pdf; do echo "$f $(mdls -raw -name kMDItemNumberOfPages "$f")"; done   # 1 y 1
grep -nE '\+34|[0-9]{3} ?[0-9]{3} ?[0-9]{3}' index.html content.js   # sin teléfonos
```

Tras un push, Pages tarda uno o dos minutos: `gh api repos/dcorreaalgaba-droid/cv-web/pages/builds/latest --jq .status`
debe dar `built`, y la URL pública mostrar el cambio.
