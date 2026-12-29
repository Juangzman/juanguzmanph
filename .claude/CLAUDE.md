# juanguzmanph.com · Portfolio de Juan Guzman (fotografía y diseño)

Contexto del proyecto para Claude Code. Lo escribió Claude a pedido de Juan para seguir acá el
trabajo hecho en el chat de Claude (septiembre a diciembre de 2026). Mantenelo al día cuando cambie
algo importante.

> El repositorio es **público**: acá nunca van contraseñas, tokens, datos bancarios ni datos privados
> de clientes. Este archivo está dentro de `.claude/`, que GitHub Pages no publica en la web.

## Cómo trabajar con Juan

- **Respondé siempre en español** (Argentina, voseo: "tenés", "hacé").
- Juan es fotógrafo y diseñador (Tucumán). No es programador: explicá en palabras simples qué
  cambió y qué tiene que hacer él, sin jerga. Usa una Mac a diario y también una PC con Windows.
- Actuá como diseñador UX/UI senior, director de arte y desarrollador front: proponé, hacé el
  cambio, revisalo visualmente (capturas en celular y escritorio) y publicalo. No pidas permiso
  para cada detalle; sí preguntá antes de cambios grandes de estructura o de estilo.
- Al terminar: una o dos frases con lo que cambió y qué revisar.
- Hay una guía paso a paso escrita para Juan en un documento de Claude ("Guía de la web
  juanguzmanph.com", https://claude.ai/artifact/DY3PazzUcgifM4YKJCTJyD, solo él puede abrirla).
  Si cambiás cómo se trabaja, avisale para que la actualicemos.

## Publicación

- Hosting: **GitHub Pages** desde `main` (`CNAME` → `www.juanguzmanph.com`). Cada publicación se
  sube también a la rama `diseno-web` (`git push origin main:diseno-web`).
- **Las páginas HTML se generan**: `python3 tools/build.py` arma `index.html`, `fotografia.html`,
  `diseno.html`, `perfil.html`, `proyectos/*.html` y el cotizador a partir de `data/*.json`. **No edites esos HTML a
  mano**: cambiá `tools/build.py`, `data/`, `css/styles.css` o `js/main.js` y volvé a generar.
- Publicar: `./actualizar.sh "qué cambié"` (hace pull, genera, commit y push a `main` y `diseno-web`).
  Tarda 3 a 5 minutos en verse. Para verificar en vivo, pedí la página con `?nc=<algo>` y sin caché.
- **Antes de tocar nada, hacé `git pull --rebase`**: Juan publica cambios desde el Interno (ver abajo)
  y GitHub genera solo las páginas cuando cambia `data/` (`.github/workflows/publicar.yml`, commit
  "Páginas generadas desde el Estudio").
- Commits en español y entendibles para Juan.
- CSS y JS llevan versión en la URL para que no queden en caché (`_ver()` en `build.py`). Las rutas
  internas se generan relativas con `relativas()`.

## Estructura

| Ruta | Qué es |
|---|---|
| `index.html` | Inicio: portada con fotos (juego para celular y juego para escritorio), frase de presentación, servicios, sobre mí, contacto. |
| `fotografia.html` | Galerías por categoría: Conciertos, Eventos, Deportes, Gastronomía, Moda, Book, Retratos. Las categorías sin fotos no se muestran (ni en los textos) y aparecen solas al cargarles la primera. |
| `diseno.html` | Diseño: áreas Web, Sistemas, Rebranding, Logos, Placas, Redes y Motion, con índice que sigue el scroll. |
| `perfil.html` | Perfil profesional para reclutadores (se entra desde un link en Sobre mí). Datos en `data/perfil.json`: el botón del CV y la experiencia aparecen solos al completar `cv` y `experiencia`. No se edita desde el Interno. Juan busca diseño gráfico, foto/video y contenido (no eligió UX/UI). |
| `proyectos/` | Casos: `villguz-web.html` (el caso principal de diseño web), `villguz.html`, `automotriz.html`. |
| `estudio-x7k2/` | **Interno**: panel privado de Juan para editar la web (ver abajo). |
| `cotizador-q4m9/` | **Cotizador privado** (antes era `/tarifario/`, público). Solo entra Juan. |
| `tarifario/sw.js` | Service worker "kill switch" que desinstala el viejo tarifario en los navegadores que lo tenían. **No borrar.** |
| `data/` | Contenido editable: `galeria.json` (categorías, fotos, portadas), `inicio.json` (portada y banda), `diseno.json` (piezas y áreas), `sitio.json` (contacto, presentación, servicios, sobre mí). |
| `css/styles.css`, `js/main.js` | Estilos y comportamiento de toda la web pública. |
| `img/` | `f/` galería, `h/` portada, `d/` diseño, `w/` capturas de webs y sistemas; logos `logo*.svg`, `isotipo.svg`. |
| `video/` | Videos de Motion (mp4 con póster). |
| `tools/` | Generador y scripts de imágenes (ver abajo). `tools/fuentes/` tiene los originales de las piezas de diseño. |

### Imágenes

- Cada foto se publica en 800 y 1600 px, en `.webp` y `.jpg`. Si el navegador desde el que Juan sube
  en el Interno no puede generar webp (algunos Safari), se guarda solo jpg y la foto queda marcada
  `webp: false` en el JSON.
- Scripts (desde la raíz del repo):
  - `python3 tools/procesar.py` → galería (`img/f`). Lee del SSD de Juan: carpeta
    "Cloude Juan Guzman Web" (variable `FOTOS_SSD`, en la Mac `/Volumes/<SSD>/Cloude Juan Guzman Web`).
  - `python3 tools/procesar_hero.py` → portada (`img/h`).
  - `cd tools && python3 procesar_diseno.py` → piezas de diseño (`img/d`), incremental.
  - `tools/procesar_web.py` + `tools/capturar_web.js` → capturas de webs/sistemas (`img/w`).
- **Cuidado:** `tools/galeria_desde_fotos.py` rehace `data/galeria.json` desde cero y **pisa lo que
  Juan haya cambiado desde el Interno**. No lo uses sin preguntarle.

## Interno (`estudio-x7k2/`)

- Link discreto "Interno" en el pie de la web (`rel="nofollow"`). Desde ahí Juan cambia sin código:
  fotos y portadas de álbumes, portada del inicio, logos, placas, redes y videos de Diseño, textos
  (presentación, servicios, sobre mí) y datos de contacto (mail, WhatsApp, Instagram, LinkedIn).
  Tiene una pestaña **Cotizador** que lo abre adentro (iframe) sin salir del Interno.
- Funciona todo en el navegador: procesa las imágenes (canvas, jpg + webp), y publica con la API de
  GitHub en **un solo commit** ("Interno: …"). Luego la Action regenera las páginas.
- Acceso: usuario y contraseña. El token de GitHub (fine-grained, solo este repo, Contents: Read and
  write) va cifrado (AES-GCM) con una clave que a su vez se cifra por usuario con PBKDF2-SHA256 de
  600.000 iteraciones. Todo eso vive en `estudio-x7k2/accesos.json`; ahí no hay nada legible.
  Sesión en `localStorage`/`sessionStorage` con la clave `estudio-sesion-juanguzmanph`.
- `estudio-x7k2/config.js` tiene los datos de la web (marca, owner, repo, rutas). Está pensado como
  **plantilla para webs de clientes**: se copia la carpeta y se cambia solo `config.js`. Para clientes
  más adelante se piensa usar Firebase o Supabase para el ingreso (todavía no se hizo).
- El cotizador usa el mismo acceso (`cotizador-q4m9/acceso.js`) y, dentro del iframe, oculta el menú,
  el pie y el contacto de la web. Su service worker se llama `cotizador-v1`. Los precios se generan
  con `tools/tarifario.py` desde `tools/tarifario.json` (ver `tools/TARIFARIO.md`).

## Marca (manual de marca de Juan, actualizado en octubre de 2026)

- Colores (variables en `css/styles.css`): tinta `#1a1a1a` (fondo, 60%), carbón `#333333`,
  fondo/blanco `#fafafa` (texto, 30%), terracota `#c27a62` (acento, 10%), **beige arena `#e5d9c5`**
  (el logo sobre oscuro). Gris secundario: **`#9a9a9a` sobre oscuro** y `#707070` sobre claro
  (el `#808080` original no daba el contraste mínimo; Juan lo corrigió también en el manual).
- Tipografías: **Bebas Neue Regular** en títulos (se probó Light y Juan la descartó: se lee peor) y
  **Geist** en textos, desde Google Fonts. Íconos Phosphor (light). Agrandir figura en el manual pero
  **no tiene licencia web**: no usarla.
- Logo: el isotipo es un monograma J/G con lente y encuadre. **El nombre "Juan Guzman" va solo en el
  menú**; en la apertura del inicio, en el contacto (marca de agua) y en el pie va **solo el isotipo**,
  en beige. Archivos: `img/isotipo.svg`, `img/logo-completo.svg`, `img/logo-beige.svg`, `img/patron.svg`
  (patrón de monogramas; hoy no se usa).

## Decisiones de diseño que ya tomó Juan

- La **portada en celular está perfecta: no tocarla**. En escritorio las fotos verticales van de a 2
  o 3 juntas, sin espacios vacíos.
- Los textos de Diseño web y Sistemas tienen que **vender**, no contar lo técnico.
- Nada de precios públicos: el tarifario público se sacó porque los clientes veían los precios.
- En Diseño se destaca el **diseño web** (caso Villguz con el último diseño de villguzrefrigeracion.com).
- Logos y placas de clientes cargados: Villguz, Vibra Dulce (logo y placas), Maggie Moon, entre otros.

## Seguridad y privacidad (obligatorio)

- **Nunca publicar el flyer de transferencias de Villguz ("Mesa de trabajo 4.jpg")**: tiene el alias
  bancario y el CUIT.
- En capturas de sistemas internos (Villguz u otros clientes) no mostrar datos reales de clientes.
- Tokens y contraseñas los crea y los pega Juan. Nunca los escribas vos ni los guardes en archivos.

## Cómo revisar un cambio antes de publicar

1. `python3 tools/build.py` y `python3 -m http.server 8000` → http://localhost:8000
2. Mirar en **celular (390 px) y escritorio (1440 px)**. Con Playwright: las fotos de la portada se
   cargan antes de mostrarse; esperá un momento antes de la captura y usá scroll `behavior:'instant'`.
3. Para probar el cotizador con Playwright, bloqueá los service workers (`serviceWorkers:'block'`).
4. Para el Interno, simulá las respuestas de la API de GitHub; no publiques de prueba en el repo real.

## Pendientes e ideas

- Ingreso con Firebase o Supabase para las webs de clientes (cuando haya un cliente).
- Juan podría sumar su manual de marca como caso del portfolio (se lo ofrecí, no lo confirmó).
- Repo relacionado: `Juangzman/villguz-refrigeracion` (web y sistemas internos de Villguz), con su
  propio `.claude/CLAUDE.md`.
