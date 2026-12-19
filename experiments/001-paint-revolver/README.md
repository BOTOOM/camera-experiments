# 001 · Paint Revolver

Experimento web de pintura controlada con gestos bimanuales.

La mano izquierda controla una ruleta de colores tipo revólver: al hacer el gesto de girar, la ruleta acumula velocidad y continúa girando con inercia. La mano derecha carga una bola de pintura con el puño y la lanza hacia el punto apuntado al abrir la mano con un empuje o flick rápido.

## Ejecutar

No requiere build ni instalación:

```bash
python3 -m http.server 4173
```

Luego abrir `http://localhost:4173/experiments/001-paint-revolver/` desde la raíz del repo. Servir la carpeta de forma aislada todavía ejecuta el experimento, pero no cargará los estilos compartidos de `assets/`.

El navegador necesita `localhost` o HTTPS para permitir acceso a la cámara.

## Gestos

- **Mano izquierda abierta:** muestra la ruleta.
- **Girar la muñeca:** transfiere velocidad a la ruleta; al soltar, sigue girando con fricción.
- **Puño derecho:** carga pintura.
- **Abrir y empujar/hacer flick:** lanza la bola hacia la mira.
- **Mira:** se calcula desde la orientación de los dedos y se muestra como crosshair.

## Fallback sin cámara

- **Clic:** lanza pintura exactamente al punto clicado.
- **Rueda del mouse o tecla C:** hace girar la ruleta con inercia.
- **Espacio:** lanza un proyectil de prueba.
- **X:** limpia el canvas.

## Stack

- HTML/CSS/JavaScript estático, con tokens y fuentes compartidos en `assets/`.
- MediaPipe Hand Landmarker (`@mediapipe/tasks-vision`) mediante CDN.
- Canvas 2D para paint, partículas, ruleta, crosshair y skeleton overlay.
- Tracking local en el navegador; el video no se envía a un servidor.

## Pendiente de calibración física

La primera versión necesita pruebas con manos reales para ajustar:

- sensibilidad y dirección del giro de muñeca;
- umbral del empuje hacia cámara;
- distancia de proyección de la mira;
- comportamiento cuando las manos se cruzan o salen del encuadre.
