---
inclusion: always
---
<!------------------------------------------------------------------------------------
   Add rules to this file or a short description and have Kiro refine them for you.
   
   Learn about inclusion modes: https://kiro.dev/docs/steering/#inclusion-modes
-------------------------------------------------------------------------------------> 

# Buenas Prácticas Serverless y AWS Emulator

- Cuando se prepare despliegue o integración con AWS, apunta explícitamente al endpoint local de AWS Emulator (`https://127.0.0.1:9297` o el puerto configurado) mediante variables de entorno, sin hardcodear secretos reales.
- Trata el resultado de `astro build` (`dist/`) como un artefacto estático listo para alojarse en un bucket de Amazon S3.
- Recuerda que AWS Emulator es para desarrollo y pruebas locales en memoria: no sustituye pruebas de IAM ni políticas de producción.