---
inclusion: always
---
<!------------------------------------------------------------------------------------
   Add rules to this file or a short description and have Kiro refine them for you.
   
   Learn about inclusion modes: https://kiro.dev/docs/steering/#inclusion-modes
-------------------------------------------------------------------------------------> 

# Arquitectura del Proyecto

- Construye una aplicación web de control de presupuesto mensual enfocada en claridad, rapidez y cero dependencias de pago.
- Separa estrictamente la interfaz visual (`src/components/`) de la persistencia de datos (`src/services/`).
- Todos los cálculos de saldo, categorías y totales deben vivir en funciones puras y tipadas, nunca mezclados dentro del JSX de presentación.
- Diseña la capa de datos (`BudgetRepository`) de modo que hoy funcione con `localStorage` sin requerir cuenta ni red, y mañana pueda respaldarse en servicios Serverless de AWS (como Amazon S3 para el bundle estático y DynamoDB/API Gateway para persistencia remota).