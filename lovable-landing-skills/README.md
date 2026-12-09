# Skills para landing pages profesionales en Lovable

Cinco skills enfocadas que se activan juntas cuando pides una landing en Lovable. Se complementan con la skill `frontend-design` de Anthropic.

| Carpeta | Para qué sirve |
|---|---|
| `design-system-agencia/` | Tokens de color, tipografía, espaciado, forma y movimiento. Incluye plantilla de tokens y pares tipográficos. |
| `landing-copy-conversion/` | Copy en español de México orientado a conversión, con estructuras por tipo de oferta y lista de palabras prohibidas. |
| `layout-anti-patrones/` | Evita los layouts típicos de IA y propone composiciones alternativas por sección. |
| `assets-reales/` | Reglas para imágenes, íconos, testimonios y datos: nada inventado, nada genérico. |
| `qa-pre-lanzamiento/` | Checklist de diseño, accesibilidad, rendimiento, tracking, SEO y GEO antes de publicar. |

## Instalación en Lovable

1. Sube esta carpeta como repositorio **público** en GitHub (ej. `tu-usuario/lovable-landing-skills`).
2. En Lovable: **Workspace settings → Skills → Add → Import from GitHub**.
3. Importa cada skill por subdirectorio, una a la vez:
   - `https://github.com/tu-usuario/lovable-landing-skills/tree/main/design-system-agencia`
   - `https://github.com/tu-usuario/lovable-landing-skills/tree/main/landing-copy-conversion`
   - `https://github.com/tu-usuario/lovable-landing-skills/tree/main/layout-anti-patrones`
   - `https://github.com/tu-usuario/lovable-landing-skills/tree/main/assets-reales`
   - `https://github.com/tu-usuario/lovable-landing-skills/tree/main/qa-pre-lanzamiento`
4. Importa también la de Anthropic:
   - `https://github.com/anthropics/skills/tree/main/skills/frontend-design`

## Uso

Prompt de arranque sugerido:

```
/design-system-agencia /landing-copy-conversion /layout-anti-patrones
Crea una landing para [cliente], [sector], en [ciudad].
Oferta: [qué vende, precio desde].
Público: [quién compra].
Acción principal: [WhatsApp / formulario / agendar].
Dirección estética: [ej. editorial sobria, industrial, cálida y cercana].
Datos reales: [años, cifras, reseñas, certificaciones].
Adjunto fotos y logo.
```

Antes de publicar:

```
/qa-pre-lanzamiento Revisa la landing completa y corrige lo que falte.
```

## Personalizar por cliente

Duplica `design-system-agencia/tokens-plantilla.md` como `tokens-[cliente].md`, rellena los valores y enlázalo desde el `SKILL.md`, o pégalo en el Knowledge del proyecto de ese cliente en Lovable.
