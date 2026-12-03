# Trazo Nail Studio — Sitio de páginas de venta (GitHub Pages)

Sitio estático sin build: HTML + CSS puro, sin frameworks ni dependencias.
Pensado para publicarse en GitHub Pages y funcionar bajo cualquier ruta base
(todas las rutas son relativas).

## Estructura

```
trazo-site/
├── index.html          → Landing del Pack Invierno y Reyes (página principal)
├── styles.css          → Estilos compartidos por todas las landings
├── README.md           → Este archivo
├── assets/
│   ├── trazo-logo.png
│   ├── cover.png       → Portada del producto
│   ├── inside.png      → Interior: diseño en 3 pasos + fila de práctica
│   ├── interior-1.png  → Interior: diseños de temporada
│   ├── interior-2.png  → Interior: diseños de Día de Reyes
│   ├── formats.png     → Formatos Carta + A4 / tamaño real
│   └── Muestra_Gratis_Carta.pdf  → Hoja de muestra gratuita (descarga directa)
├── ano-nuevo/
│   ├── index.html      → Landing del Pack Año Nuevo
│   └── assets/         → Portada e interiores del producto (cover, inside,
│                         interior-1, interior-2, formats)
├── san-valentin/
│   ├── index.html      → Landing del Pack San Valentín
│   └── assets/         → Portada e interiores del producto
├── novias/
│   ├── index.html      → Landing de Nail Art para Novias
│   └── assets/         → Portada e interiores del producto
└── combo/
    ├── index.html      → Landing del Super Combo Trazo (los 6 cuadernos)
    └── assets/         → Imágenes de Mano Alzada, el cuaderno principal
```

Las landings de subcarpeta comparten `../styles.css`, el logotipo
(`../assets/trazo-logo.png`) y la hoja de muestra gratuita
(`../assets/Muestra_Gratis_Carta.pdf`); cada una usa su propia carpeta
`assets/` para la portada y los interiores de su producto.

## Páginas publicadas

Base: `https://mederrachak-commits.github.io/trazo-nail-studio/`

| Página | URL |
|---|---|
| Pack Invierno y Reyes | `https://mederrachak-commits.github.io/trazo-nail-studio/` |
| Pack Año Nuevo | `https://mederrachak-commits.github.io/trazo-nail-studio/ano-nuevo/` |
| Pack San Valentín | `https://mederrachak-commits.github.io/trazo-nail-studio/san-valentin/` |
| Nail Art para Novias | `https://mederrachak-commits.github.io/trazo-nail-studio/novias/` |
| Super Combo Trazo | `https://mederrachak-commits.github.io/trazo-nail-studio/combo/` |

## Cómo agregar la landing de otro producto

Cada producto nuevo lleva la misma estructura. Para crear una landing nueva:

1. Crea una carpeta con el slug del producto, por ejemplo `ano-nuevo/`.
2. Copia `index.html` dentro de esa carpeta y ajústale la ruta del CSS a
   `../styles.css` y las imágenes a su propia carpeta `assets/` local
   (o a `../assets/` si se comparten).
3. Reemplaza en la copia:
   - Título, descripción y etiquetas `og:` del `<head>`.
   - El enlace de compra (todos los botones) por el enlace `go.hotmart.com`
     del producto.
   - El precio, el conteo de páginas/diseños y la lista «Lo que incluye»
     con los datos exactos del `resumen.md` del producto.
   - Las imágenes de portada e interiores por las del producto.
   - La hoja de muestra gratuita, si el producto tiene una.
4. Verifica que todos los archivos referenciados existan en `assets/`
   y que ningún texto quede como marcador.

## Reglas de la marca (no romper al copiar la plantilla)

Fuente de verdad: `~/workspace/hotmart-products/brand/brand-voice-kit.md`.

- Eslogan: **«Diseños reales, paso a paso de verdad»**.
- Voz de maestra / hermana mayor: primero el problema, después la prueba,
  y el precio al final, junto a la garantía.
- Conteos exactos y honestos: si son 20 diseños, se dice 20. Cero relleno.
- **Sin lenguaje de descuento**: nada de precios tachados inventados,
  cuentas regresivas falsas ni «ofertas» permanentes.
- **Sin promesas de ingresos** ni resultados milagro: se vende práctica,
  técnica y progreso visible.
- Precio siempre como «Precio final con IVA incluido» y garantía de
  15 días visible junto al botón de compra.
- Español de México, siempre.

## Publicación en GitHub Pages

1. Sube el contenido de esta carpeta a la raíz del repositorio
   (o a `/docs`, según la configuración del repo).
2. En GitHub: *Settings → Pages → Build and deployment → Deploy from a branch*,
   rama principal y carpeta raíz.
3. El sitio funciona igual en `usuario.github.io/repo/` o con dominio
   personalizado, porque ninguna ruta es absoluta.
