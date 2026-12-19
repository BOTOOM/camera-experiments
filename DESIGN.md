# Diseño — Camera Experiments

## Dirección

Laboratorio nocturno y técnico: una pared oscura donde la pintura y los landmarks de la cámara son el elemento brillante. El chrome se mantiene quieto, preciso y casi invisible; el color fuerte pertenece al contenido del experimento, no a la interfaz.

## Tokens

- Fondo: `#07080d`
- Superficie: `#11141c`
- Superficie elevada: `#1a1e28`
- Texto: `#eef0f5`
- Texto secundario: `#a3a9b8`
- Texto muted: `#7a8296`
- Hairline: texto primario al 9–16%
- Acento: `#67e8f9`, usado con moderación para foco, marca y selección
- Familia UI: Instrument Sans 400/500
- Familia display: Bricolage Grotesque 400/500
- Radio: 8–10px en controles, 12–20px en tarjetas y paneles
- Movimiento: `cubic-bezier(0.22, 1, 0.36, 1)`, 120–180ms en controles

## Reglas

- Botones primarios blancos con texto oscuro; secundarios en superficie elevada con hairline.
- Sin gradientes decorativos, gradient text, glows de chrome, blobs ni emojis como iconos.
- Las manchas de pintura pueden ser saturadas porque son contenido del experimento.
- La navegación entre experimentos siempre debe ser visible desde la landing y desde cada experimento.
- Cada experimento debe seguir funcionando como HTML estático sin build.
