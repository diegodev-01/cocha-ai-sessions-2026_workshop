# Tareas de Implementación - Budget App

## Fase 0: Verificación del Entorno

- [ ] **Tarea 0:** Verificar entorno de desarrollo
  - Detectar si se está usando `npm` o `pnpm`
  - Verificar versión de Node.js instalada
  - Verificar disponibilidad de Node en la línea de comandos del sistema
  - Si Node no está disponible en el PATH, sugerir instalación o uso de NVM
  - Registrar las versiones encontradas en un archivo `.env.local`
  - Documento: validar que `package.json` y `pnpm-lock.yaml` / `package-lock.json` existan

## Fase 1: Tipos y Funciones (Completado)

- [x] **Tarea 1:** Crear tipos en `src/types/budget.ts` y funciones puras
- [x] **Tarea 2:** Implementar `BudgetRepository` e `localStorageRepo.ts`

## Fase 2: Componentes UI (Completado)

- [x] **Tarea 3:** Construir `BudgetSummary.tsx` y `ExpenseForm.tsx`
- [x] **Tarea 4:** Construir `ExpenseList.tsx` con filtro y eliminación
- [x] **Tarea 5:** Integrar componentes en `src/pages/index.astro`

## Fase 3: Estilos (Completado)

- [x] **Tarea 6:** Configurar Tailwind CSS y estilos globales

## Fase 4: Notificaciones y Estado (Completado)

- [x] **Tarea 7:** Implementar Toast para notificaciones
- [x] **Tarea 8:** Actualizar estado en localStorage

## Fase 5: Mejoras y Validaciones

- [ ] **Tarea 9:** Agregar validación de presupuesto negativo y alertas visuales
  - Si saldo restante < 15% del presupuesto, mostrar alerta roja
  - Si saldo restante es negativo, mostrar alerta crítica
  - Actualizar `BudgetSummary.tsx` con estas validaciones

- [ ] **Tarea 10:** Agregar soporte para ingresos además de gastos
  - Extender tipos `Expense` → `Transaction` con campo `type: 'income' | 'expense'`
  - Actualizar `ExpenseForm.tsx` para seleccionar tipo de movimiento
  - Actualizar cálculos en `BudgetSummary.tsx` para incluir ingresos

- [ ] **Tarea 11:** Agregar filtro por rango de fechas en `ExpenseList.tsx`
  - Permitir seleccionar fecha inicio y fin
  - Filtrar transacciones por rango
  - Mantener filtro por categoría funcional

- [ ] **Tarea 12:** Implementar exportación de datos a CSV
  - Botón "Descargar CSV" en `ExpenseList.tsx`
  - Incluir campos: Concepto, Monto, Tipo, Categoría, Fecha
  - Usar nombre de archivo con timestamp

- [ ] **Tarea 13:** Agregar modo oscuro (Dark Mode)
  - Crear hook `useDarkMode` con localStorage
  - Integrar toggle en header
  - Aplicar estilos Tailwind dark: a toda la app

- [ ] **Tarea 14:** Verificar accesibilidad (WCAG 2.1 AA)
  - Revisar contraste de colores
  - Validar atributos aria-label en botones
  - Probar con navegación por teclado

- [ ] **Tarea 15:** Crear tests unitarios
  - Tests para funciones de cálculo en `src/types/budget.ts`
  - Tests para `localStorageRepo.ts`
  - Tests para componentes usando React Testing Library

## Notas
- **Build:** `pnpm run build` ✓ Exit code 0
- **Dev:** `pnpm run dev` ✓ Servidor inicia correctamente
- **Tailwind:** Configurado con v4.3.5 y `@tailwindcss/postcss`
- **React:** Integrado con Astro 7.4.13 usando `client:only="react"`
