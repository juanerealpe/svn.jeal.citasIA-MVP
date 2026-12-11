# Arquitectura y Reglas del Proyecto: CitasIA MVP

## Stack Tecnológico
- Backend: .NET Minimal APIs (C#).
- Base de Datos: SQLite (entorno local y despliegue gratuito).
- IA: Integración mediante abstracciones limpias y GitHub Models.

## Reglas de Ingeniería (Estrictas)
1. Seguir Vertical Slice Architecture: agrupar por funcionalidad (ej. /Features/Citas).
2. Validar todas las entradas del usuario (prevención de inyección y OWASP Top 10).
3. No dejar credenciales quemadas (hardcoded) en el código fuente.
4. Todo endpoint nuevo debe incluir manejo estructurado de errores (ProblemDetails).
