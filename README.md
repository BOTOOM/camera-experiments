# Camera Experiments

Colección de experimentos interactivos controlados por cámara, gestos y visión artificial.

## Ejecutar localmente

No requiere build ni instalación:

```bash
python3 -m http.server 4173
```

Abrir `http://localhost:4173/` para ver la landing o entrar directo a un experimento. El navegador necesita `localhost` o HTTPS para permitir acceso a la cámara.

## Experimentos

Los experimentos viven en `experiments/`, cada uno en una carpeta autocontenida.

1. [Paint Revolver](experiments/001-paint-revolver/) — ruleta de color con inercia y lanzamiento de pintura mediante gestos bimanuales.
2. [Finger Forms](experiments/002-finger-forms/) — formas 3D por número de dedos, con chispas y órbita entre manos.

## Publicación

El sitio es estático y está preparado para GitHub Pages mediante `.github/workflows/pages.yml`. La landing raíz (`index.html`) enlaza todos los experimentos disponibles.

## Diseño

Las decisiones visuales compartidas están en [DESIGN.md](DESIGN.md); las fuentes y estilos base viven en `assets/`.
