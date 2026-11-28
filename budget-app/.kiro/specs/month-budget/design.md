# Diseño Técnico: Web de Presupuesto Mensual

## Estructura de Datos (`src/types/budget.ts`)
- `Category`: `'Vivienda' | 'Alimentación' | 'Transporte' | 'Ocio' | 'Salud' | 'Otros'`
- `TransactionType`: `'expense' | 'income'`
- `Transaction`: `{ id: string; title: string; amount: number; type: TransactionType; category: Category; createdAt: string }`
- `BudgetState`: `{ monthlyBudget: number; transactions: Transaction[] }`

## Capa de Persistencia (`src/services/budgetRepository.ts`)
- Define la interfaz `BudgetRepository` con métodos `load(): BudgetState` y `save(state: BudgetState): void`.
- `localStorageRepo.ts` implementa `BudgetRepository` leyendo y escribiendo en `localStorage` bajo la clave `kiro_budget_v1`, manejando JSON corrupto con un estado inicial seguro.
- Este diseño desacoplado permite que el frontend no dependa de un servidor backend durante el taller y pueda evolucionar hacia un backend Serverless en AWS sin reescribir la UI.

## Componentes React
- `BudgetSummary.tsx`: muestra presupuesto base, total de gastos, saldo restante y barra/alerta de porcentaje.
- `ExpenseForm.tsx`: formulario controlado con validación y envío de nuevos movimientos.
- `ExpenseList.tsx`: listado filtrable por categoría con botón de eliminar.