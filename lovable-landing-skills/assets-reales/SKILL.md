---
name: assets-reales
description: Usar al agregar imágenes, íconos, ilustraciones, videos, logos, testimonios o datos de ejemplo a una landing page. Garantiza que el contenido visual y los datos se vean reales, del cliente y verificables, no genéricos ni inventados.
---

# Assets y datos reales

## Imágenes
1. **Prioridad**: fotos del cliente (subidas al proyecto) > renders o fotos del producto real > stock curado (Unsplash/Pexels) con búsqueda específica > placeholder marcado.
2. Si no hay imagen real, usa un placeholder honesto: bloque con el color `--bg-alt`, proporción correcta y texto `[FOTO: descripción de lo que debe ir]`. Nunca rellenes con una imagen genérica que no corresponde.
3. Stock solo si es específico del contexto: ciudad, tipo de cliente, producto similar. Evita gente sonriendo frente a laptops, apretones de manos y oficinas de cristal.
4. Prohibido: ilustraciones 3D genéricas, personajes isométricos, blobs abstractos, imágenes generadas por IA con manos, texto o caras raras.
5. Trata las fotos con un criterio común: misma temperatura de color, mismo tipo de encuadre, recortes intencionados (`object-position`).
6. Toda imagen con `alt` descriptivo en español, `width`/`height` definidos, `loading="lazy"` excepto la del hero, y formato WebP/AVIF cuando se pueda.

## Íconos
- Úsalos solo donde ayudan a escanear (contacto, especificaciones, pasos). No en cada bullet.
- Un solo set y un solo grosor de trazo. Tamaño y color coherentes con la tipografía.
- Considera números, versalitas o pequeños elementos gráficos de marca en vez de íconos.

## Datos, testimonios y logos
- Nunca inventes nombres, cargos, empresas, cifras, reseñas, certificaciones ni logos de clientes.
- Si el dato no está en el brief o en el proyecto, deja `[DATO: …]` visible para que el equipo lo complete.
- Datos de ejemplo en mockups de producto (tablas, dashboards): verosímiles para México (nombres comunes, montos en MXN, ciudades reales), nunca "John Doe", "Lorem ipsum" o "$1,234".

## Video
- Si hay video, autoplay silenciado, en loop, corto (6–15 s), con `poster` y versión ligera para móvil.
