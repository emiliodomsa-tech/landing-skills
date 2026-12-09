# Plantilla de tokens

Rellena estos valores por cliente. Duplica este archivo como `tokens-[cliente].md` si manejas varias marcas en el mismo workspace.

```css
:root {
  /* Color */
  --brand: ;            /* color dominante de marca */
  --brand-ink: ;        /* versión oscura para texto sobre claro */
  --accent: ;           /* acento para CTA y detalles (uso < 10 %) */
  --bg: ;               /* fondo principal, nunca #ffffff puro si la marca es cálida */
  --bg-alt: ;           /* fondo de secciones alternas */
  --ink: ;              /* texto principal, nunca #000 puro */
  --ink-muted: ;        /* texto secundario */
  --line: ;             /* bordes y divisores */

  /* Tipografía */
  --font-display: ;     /* títulos */
  --font-body: ;        /* cuerpo */
  --step-h1: clamp(2.75rem, 6vw, 5.5rem);
  --step-h2: clamp(2rem, 4vw, 3.5rem);
  --step-h3: 1.5rem;
  --step-body: 1.0625rem;
  --step-small: 0.875rem;

  /* Forma */
  --radius: ;           /* un solo radio dominante */
  --shadow-1: ;         /* sombra sutil */
  --shadow-2: ;         /* sombra de elevación (opcional) */

  /* Espaciado de sección */
  --section-y: clamp(5rem, 10vw, 10rem);

  /* Movimiento */
  --ease: cubic-bezier(0.22, 1, 0.36, 1);
  --dur: 280ms;
}
```

## Ejemplos de direcciones completas

**Inmobiliaria premium**
- bg `#F6F2EC` (hueso), ink `#1C1A17`, brand `#2F3B2F` (verde olivo profundo), accent `#B8895A` (latón)
- Display: Fraunces o Cormorant Garamond · Body: Instrument Sans
- Radio 0–2 px, fotos a sangre, mucho aire

**Fintech confiable**
- bg `#F7F8F6`, ink `#0E1512`, brand `#0F3D2E` (verde banco), accent `#D4F25A` (lima)
- Display: Geist o General Sans en peso alto · Body: IBM Plex Sans
- Radio 12 px, bordes finos, números tabulares

**Servicio local cercano (fumigación, mascotas, talleres)**
- bg `#FFFBF3`, ink `#1F1A14`, brand `#E2562B` (naranja terracota), accent `#1F4E5F`
- Display: Bricolage Grotesque · Body: DM Sans
- Radio 20 px, ilustración o foto real del equipo, tono cálido

**Automotriz / industrial**
- bg `#0F0F10`, ink `#F2F2F0`, brand `#C8102E` o el color de la marca del fabricante, accent `#E8E6E1`
- Display: Barlow Condensed o Oswald en mayúsculas · Body: Manrope
- Radio 0, contraste alto, fotografía de producto grande
