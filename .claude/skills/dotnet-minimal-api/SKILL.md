---
name: dotnet-minimal-api
description: Genera endpoints en .NET Minimal APIs siguiendo Vertical Slice Architecture y buenas prácticas de seguridad.
---
# Instrucciones de Ejecución
Cuando el usuario solicite crear una nueva funcionalidad o endpoint:
1. Crea una carpeta dentro de `Features/[NombreDominio]`.
2. Define el `Request`, el `Response` y el `Handler` en un mismo archivo o archivos cohesivos.
3. Incluye validación de datos de entrada antes de tocar SQLite.
4. Registra la ruta usando `MapGroup` y documenta los códigos de estado HTTP (`Produces`).
