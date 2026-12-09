---
name: design-system-agencia
description: Usar al crear o modificar cualquier página, sección o componente visual de una landing page. Define y hace cumplir el sistema visual (color, tipografía, espaciado, radios, sombras, movimiento) para que el sitio se vea diseñado a propósito y no generado por IA.
---

# Design system de la landing

## Antes de escribir código
1. Busca si el proyecto ya tiene tokens definidos (`tailwind.config`, `index.css`, variables CSS). Si existen, úsalos y no inventes nuevos.
2. Si no existen, pide o deduce del brief: marca, sector, público y tono (ej. "inmobiliaria premium", "fintech confiable", "servicio local cercano").
3. Elige UNA dirección estética y nómbrala en una línea antes de construir (ej. "editorial sobria con serif y mucho aire", "industrial con contraste alto y tipografía condensada"). Todo debe responder a esa dirección.
4. Define los tokens con la plantilla de [tokens-plantilla.md](./tokens-plantilla.md) y regístralos como variables CSS + `tailwind.config` antes de crear componentes.

## Color
- Paleta cerrada: 1 color de marca dominante, 1 acento, neutros con temperatura (cálidos o fríos, nunca gris puro `#6b7280` por defecto) y 1 color de estado si hace falta.
- El acento se usa con moderación (CTA, subrayados, detalles). Si aparece en más del 10 % de la pantalla, deja de ser acento.
- Prohibido: degradado morado/azul/rosa sobre blanco, `indigo-500`/`violet-600` de Tailwind por defecto, glassmorphism sin motivo, fondos negros con brillos neón genéricos.
- Si el cliente no tiene paleta, deriva una del sector y del contexto (materiales, ciudad, producto), no de la paleta por defecto de Tailwind.

## Tipografía
- Usa un par con carácter de [pares-tipograficos.md](./pares-tipograficos.md) o uno equivalente. Prohibido como fuente principal: Inter, Roboto, Arial, Open Sans, Poppins, Montserrat, Space Grotesk y fuentes del sistema.
- Escala con contraste real: H1 entre 3 y 5 veces el tamaño del cuerpo en desktop. Nada de títulos tímidos.
- Ajusta `letter-spacing` en títulos grandes (negativo, -0.02em a -0.04em) y `line-height` ajustado (1.0–1.15). Cuerpo de 16–18 px con `line-height` de 1.5–1.7 y ancho máximo de 60–75 caracteres.
- Máximo 2 familias. Los pesos se usan con intención: no todo en `font-semibold`.

## Espaciado y ritmo
- Base de 4 u 8 px. Secciones con aire generoso (96–160 px verticales en desktop), pero variando: no todas las secciones con el mismo padding.
- Alinea todo a una retícula de 12 columnas y rómpela a propósito en 1 o 2 momentos de la página.

## Forma
- Un solo radio dominante para todo el sitio (ej. 0, 4 px o 16 px), no `rounded-2xl` mezclado con `rounded-md`.
- Sombras: una o dos definidas, suaves y coherentes. Mejor bordes finos y contraste de fondo que sombras grandes difusas en todo.

## Movimiento
- Una entrada orquestada al cargar (aparición escalonada del hero) vale más que animar cada tarjeta.
- Duraciones de 150–400 ms, easing personalizado (`cubic-bezier(0.22, 1, 0.36, 1)`), nunca `bounce`.
- Respeta `prefers-reduced-motion`.

## Consistencia
Los componentes nuevos deben verse de la misma familia que los existentes: mismos radios, mismo peso de sombra, mismo comportamiento en hover. Si un valor no está en los tokens, no se agrega.
