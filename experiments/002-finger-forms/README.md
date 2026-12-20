# 002 · Finger Forms

Experimento WebGL controlado por webcam: cada mano crea una forma tridimensional según el número de dedos visible.

## Gestos

- **1 dedo:** pirámide.
- **2 dedos:** cubo.
- **3 dedos:** dodecaedro, un sólido de caras pentagonales.
- **4 dedos:** estrella de Moravia estrellada.
- **5 dedos:** teseracto rotatorio con proyección 4D.

Cada mano tiene un color propio. Al acercarlas, las formas vibran y emiten chispas; al juntarlas mucho, entran en una órbita central. Si la mano se detiene pero mantiene el número de dedos, la figura permanece. Si la mano sale de cámara o baja todos los dedos, desaparece.

## Ejecutar

Sirve el repositorio desde la raíz:

```bash
python3 -m http.server 4173
```

Abre `http://localhost:4173/experiments/002-finger-forms/`.

También incluye **Probar sin cámara**, que simula dos manos, cambios de dedos y acercamiento orbital.

## Stack

HTML/CSS/JavaScript estático, Three.js por CDN, MediaPipe Hand Landmarker por CDN y estilos compartidos desde `assets/`.
