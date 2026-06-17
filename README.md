# Mondrian — Pinta con tus Manos

> Instalación interactiva web. Pinta composiciones reales de Piet Mondrian moviendo tus manos frente a una cámara.

Una instalación de arte interactiva, sin contacto, basada en navegador. Reproduce cuadrículas reales de obras de Piet Mondrian y te deja pintarlas con gestos: **cierra el puño** para tomar un color, **abre la mano** para soltarlo en una celda. Sin ratón, sin teclado, sin tocar nada — solo tu cámara y tus manos.

Pensada para museos, galerías, espacios educativos y exhibiciones.

---

## ✨ Características

- 🎨 **6 composiciones reales de Mondrian** (1921 — 1942), cuadrículas exactas
- ✋ **Detección de manos en tiempo real** con MediaPipe Hands (modelo lightweight)
- ✊ **Gesto de puño cerrado** para agarrar — mucho más legible a distancia que un pellizco
- 🎯 **Puntero anclado al centroide de la palma** (promedio de 5 landmarks) → mínimo jitter
- 📐 **Pipeline minimalista**: filtro de mediana de 3 frames + One Euro filter bien tuneado. Sin predicciones especulativas, sin capas de suavizado encimadas.
- ❄️ **Cursor congelado + transición suave al soltar** (280 ms quieto + 240 ms deslizando) — sin saltos al pintar
- 📸 **Captura y descarga PNG** de tu composición en alta resolución (2048×2048)
- 🔄 Cambio de obra con el botón "Nuevo"
- 📱 Responsive: 1080p / 768p / 720p
- 🎭 Diseño claro inspirado en Mondrian + tipografía Jost
- 🪶 **Sin build step, sin npm install** — un solo archivo HTML

---

## 🚀 Inicio rápido

### Requisitos
- Webcam (integrada o USB)
- Navegador moderno: Chrome, Firefox, Safari o Edge
- **HTTPS** o `localhost` (la API getUserMedia lo exige por seguridad)

### Probar localmente

⚠️ **No abras `index.html` con doble clic.** Eso usa el protocolo `file://` y la cámara no funciona. Necesitas servirlo por HTTP.

```bash
# Opción 1 — Python (suele estar preinstalado)
python3 -m http.server 8000

# Opción 2 — Node.js
npx serve .

# Opción 3 — PHP
php -S localhost:8000
```

Luego abre **http://localhost:8000** en tu navegador.

---

## 🌐 Desplegar en producción

Cualquier hosting estático con HTTPS funciona. Estos tres son gratis y se montan en 2 minutos:

### GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/mondrian-pinta.git
git push -u origin main
```

Luego en GitHub: **Settings → Pages → Source: `main` → `/(root)` → Save**.

Tu instalación quedará en: `https://TU_USUARIO.github.io/mondrian-pinta/`

### Netlify

Arrastra el `index.html` (o la carpeta completa) a [app.netlify.com/drop](https://app.netlify.com/drop). URL en segundos.

O conecta tu repo:
1. New site from Git → escoge tu repositorio
2. Build command: (vacío)
3. Publish directory: `/`
4. Deploy

### Vercel

```bash
npx vercel
```

Acepta los defaults. Listo.

---

## 🎛️ Configuración / Tuning

Todos los parámetros importantes están en el bloque `CONFIG` al inicio del `<script>`. Los más relevantes si necesitas ajustar a tu sala/cámara/distancia:

| Parámetro | Default | Qué hace |
|-----------|---------|----------|
| `GRAB_CLOSE` | `1.42` | Umbral para detectar puño cerrado. Bájalo (1.3) si tarda en agarrar. |
| `GRAB_OPEN` | `1.68` | Umbral para detectar mano abierta. Súbelo (1.8) si se abre sola. |
| `OE_MIN_CUTOFF` | `0.4` | Estabilidad del puntero al reposo. Más bajo = más quieto. Bájalo a `0.2` si todavía tiembla. |
| `OE_BETA` | `8.0` | Respuesta del puntero al moverse. Más alto = más ágil. Súbelo a `10.0` si sientes lag al mover la mano. |
| `MEDIAN_N` | `3` | Tamaño del filtro de mediana sobre el landmark crudo. Súbelo a `5` para más estabilidad (a costa de 1 frame extra de lag). |
| `RELEASE_FREEZE_MS` | `280` | Tiempo que el cursor queda fijo tras pintar una celda. |
| `POST_FREEZE_MS` | `240` | Tiempo de la transición suave del cursor desde el punto pintado de vuelta a seguir la mano. |
| `START_HOLD_MS` | `3000` | Tiempo de mantener la mano sobre "Iniciar" para entrar al modo de pintura. |
| `POINTER_GAIN` | `4.5` | Factor de amplificación del movimiento. Más alto = recorres más pantalla con menos movimiento de mano. |
| `ANCHOR_MIN` / `ANCHOR_MAX` | `0.08` / `0.28` | Velocidad con la que el cursor sigue la mano mientras se está agarrando un color. |

---

## 🧑‍🎨 Cómo se usa (guía para el visitante)

1. Sitúate a **1 — 2 metros** de la cámara
2. **Mueve tu mano** abierta: el puntero la sigue
3. Posiciona el puntero sobre una **pastilla de color**
4. **Cierra el puño** para tomar el color (verás el cursor cambiar de color)
5. **Mueve la mano** hacia una celda del lienzo blanco
6. **Abre la mano** para soltar el color en esa celda
7. Repite con los colores que quieras (Rojo, Azul, Amarillo, Negro, Borrar)
8. Pulsa "**Capturar**" cerrando el puño sobre ese botón → descarga tu PNG
9. Pulsa "**Nuevo**" para cambiar a otra composición de Mondrian

---

## 📐 Obras incluidas

| Obra | Año | Museo |
|------|-----|-------|
| Composición con rojo, azul y amarillo | 1930 | Kunsthaus Zúrich |
| Composición II en rojo, azul y amarillo | 1929 | Kunstsammlung NRW |
| Composición C (n.º III) | 1935 | Tate, Londres |
| Composición en rojo, azul, amarillo y gris | 1921 | Toledo Museum of Art |
| Composición en rojo, azul y amarillo | 1937 — 42 | MoMA, Nueva York |
| Tableau I | 1921 | Gemeentemuseum Den Haag |

---

## 🛠️ Stack técnico

- **HTML5 + CSS3 + JavaScript vanilla** — sin frameworks, sin bundler, sin transpilación
- **[MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html)** vía CDN — modelo `complexity: 0` (lightweight) para inferencia rápida
- **[Google Fonts — Jost](https://fonts.google.com/specimen/Jost)** vía CDN
- 1 archivo HTML autocontenido (~80 KB)

### Detalles de implementación que pueden interesar

- **Filtro de mediana de 3 frames** sobre el landmark crudo para matar picos atípicos de MediaPipe
- **One Euro Filter** para suavizado adaptativo: muy estable al reposo (`minCutoff = 0.4 Hz`), muy responsivo en movimiento (`beta = 8.0`)
- **Punto de seguimiento = centroide de la palma** (promedio de wrist + 4 nudillos MCP) — 5 landmarks promediados, mínimo ruido y no se desplaza al cerrar/abrir el puño
- **Detección de gesto basada en razón** `tip-to-wrist / mcp-to-wrist` promediada en 4 dedos (señal ~2× separada entre estados, mucho más robusta que el pinch tradicional)
- **Histéresis + speed-gate** en el cambio de estado para evitar releases accidentales durante movimientos rápidos
- **Anchor adaptativo** durante el agarre (lento cerca de la celda objetivo, rápido en trayectos largos)
- **Release freeze + transición smoothstep**: tras soltar un color el cursor queda inmóvil 280 ms en el punto exacto donde pintaste, luego se desliza suavemente en 240 ms hasta donde la mano está ahora — sin saltos visibles

---

## 📜 Licencia

Código bajo licencia [MIT](LICENSE) — úsalo libremente, modifícalo, distribúyelo.

Las obras de **Piet Mondrian** (1872 — 1944) están en dominio público desde 2015 (70 años tras la muerte del autor en la mayoría de jurisdicciones).

---

## 🤝 Créditos

- **Diseño + código:** [Tu nombre]
- **Hand tracking:** [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) — Google
- **Filtro de suavizado:** [The 1€ Filter](https://gery.casiez.net/1euro/) — Géry Casiez, Nicolas Roussel, Daniel Vogel
- **Tipografía:** [Jost](https://indestructibletype.com/Jost.html) — Owen Earl
- **Inspiración:** las composiciones neoplásticas de **Piet Mondrian**

---

¿Encontraste un bug o tienes una idea? Abre un [issue](../../issues) o un [pull request](../../pulls).
