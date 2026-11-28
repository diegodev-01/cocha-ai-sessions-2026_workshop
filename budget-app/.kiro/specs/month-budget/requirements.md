# Especificación de Requisitos: Web de Presupuesto Mensual

## Objetivo
Permitir que una persona defina su presupuesto mensual, registre gastos e ingresos por categoría y vea en tiempo real cuánto le queda disponible.

## Historias de Usuario y Criterios de Aceptación

1. **Definir presupuesto mensual**
   - Como usuario quiero ingresar o actualizar mi presupuesto base del mes.
   - Criterio: Si ingreso un número mayor o igual a 0, el saldo disponible se recalcula al instante y persiste al recargar la página.

2. **Registrar movimientos (gasto o ingreso)**
   - Como usuario quiero agregar un movimiento con concepto, monto, tipo (`gasto` o `ingreso`) y categoría (`Vivienda`, `Alimentación`, `Transporte`, `Ocio`, `Salud`, `Otros`).
   - Criterio: Si el concepto está vacío o el monto es menor o igual a 0, se muestra un mensaje de error claro y no se guarda el registro.

3. **Eliminar un movimiento**
   - Como usuario quiero borrar un movimiento registrado por error.
   - Criterio: Al eliminarlo, la lista y los totales (ingresos, gastos y saldo restante) se actualizan inmediatamente.

4. **Visualizar resumen y alertas de límite**
   - Como usuario quiero ver mi presupuesto total, total gastado y saldo restante.
   - Criterio: Si el saldo restante baja del 15% del presupuesto o es negativo, se muestra una alerta visual clara.