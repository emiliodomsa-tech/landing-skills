---
name: qa-pre-lanzamiento
description: Usar cuando se pida revisar, auditar o preparar para publicación una landing page, o antes de decir que una landing está terminada. Checklist de calidad visual, técnica, tracking, SEO y visibilidad en buscadores con IA.
---

# QA antes de publicar una landing

Revisa cada punto. Reporta al final una lista con ✅ cumplido, ⚠️ a mejorar y ❌ falta, y corrige lo que se pueda corregir en el código.

## 1. Diseño (prueba "no parece IA")
- [ ] Fuentes, colores y radios salen de los tokens definidos; no hay valores sueltos.
- [ ] Ninguna fuente prohibida (Inter, Roboto, Poppins, Montserrat, etc.) como principal.
- [ ] No hay degradado morado/azul genérico, badge tipo píldora con emoji ni fila de 3 tarjetas con ícono.
- [ ] Cada sección tiene una composición distinta de la anterior.
- [ ] Ningún texto contiene palabras de la lista prohibida de `landing-copy-conversion`.
- [ ] No quedan testimonios, cifras o logos inventados; los `[DATO: …]` pendientes están listados.

## 2. Responsive y accesibilidad
- [ ] Revisado en 375, 768, 1280 y 1536 px. Sin scroll horizontal.
- [ ] Contraste AA mínimo (4.5:1 en texto, 3:1 en texto grande y UI).
- [ ] Foco visible en todos los elementos interactivos; navegación por teclado completa.
- [ ] Botones y enlaces con área táctil ≥ 44 px.
- [ ] Un solo H1; jerarquía de encabezados sin saltos.
- [ ] `prefers-reduced-motion` respetado.

## 3. Rendimiento
- [ ] Imagen del hero optimizada, con `fetchpriority="high"` y sin lazy.
- [ ] Resto de imágenes lazy, en WebP/AVIF, con dimensiones definidas (sin CLS).
- [ ] Solo los pesos de fuente usados; `font-display: swap`.
- [ ] Sin librerías pesadas para animaciones simples.

## 4. Conversión y tracking
- [ ] Una acción principal clara y repetida (hero, mitad, final).
- [ ] Formularios cortos, con validación, mensaje de éxito y de error en español.
- [ ] Enlace de WhatsApp con mensaje prellenado (`https://wa.me/52XXXXXXXXXX?text=...`).
- [ ] Meta Pixel y GA4 instalados (o espacio preparado) con eventos: `Lead`/`generate_lead`, `Contact`, clic en WhatsApp, envío de formulario.
- [ ] UTMs se conservan al enviar el formulario (campos ocultos `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `fbclid`, `gclid`).
- [ ] Aviso de privacidad enlazado en formularios (LFPDPPP).

## 5. SEO on-page
- [ ] `<title>` de 50–60 caracteres y meta description de 140–160, únicos.
- [ ] Open Graph y Twitter Card con imagen 1200×630.
- [ ] `lang="es-MX"`, canonical, favicon y `robots` correctos.
- [ ] Schema JSON-LD adecuado: `LocalBusiness`, `Organization`, `Product`, `RealEstateListing`, `FAQPage` según el caso.
- [ ] URLs legibles y sitemap si hay más de una página.

## 6. Visibilidad en buscadores con IA (GEO/AEO)
- [ ] El contenido clave está en HTML renderizado, no solo en imágenes o scripts.
- [ ] Respuestas directas y autocontenidas en el FAQ (la pregunta tal cual la haría un usuario, y la respuesta en la primera frase).
- [ ] Datos verificables: nombre del negocio, ubicación, servicios, precios desde, horarios, de forma consistente con Google Business Profile.
- [ ] `llms.txt` opcional en la raíz con resumen del negocio y enlaces clave.

## 7. Legal y contenido final
- [ ] Términos de promociones, vigencias y letra pequeña visibles cuando hay precios u ofertas.
- [ ] Datos de contacto, razón social y aviso de privacidad reales.
- [ ] Ortografía y acentos revisados.
