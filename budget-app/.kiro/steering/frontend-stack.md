---
inclusion: always
---
<!------------------------------------------------------------------------------------
   Add rules to this file or a short description and have Kiro refine them for you.
   
   Learn about inclusion modes: https://kiro.dev/docs/steering/#inclusion-modes
-------------------------------------------------------------------------------------> 

# Stack Frontend: Astro + React

- Usa Astro para la estructura de página (`src/pages/index.astro` y `src/layouts/BaseLayout.astro`) e islas interactivas de React (`client:load` o `client:visible`) solo donde haya estado o interacción.
- Escribe todo en TypeScript estricto (`strict: true`). Evita `any`.
- Mantén los componentes de React pequeños, con props explícitas y formateo de moneda consistente.
- Incluye estados vacíos claros, validación básica en formularios (montos positivos y descripción no vacía) y diseño adaptable a móvil y escritorio.