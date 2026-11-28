# CitaSalud Lima
Sistema web y móvil para la gestión de citas y seguimiento de controles médicos.

## Estructura del repositorio
- `backend/`: servicios y API.
- `frontend/`: interfaz web/móvil.
- `database/`: modelo y scripts de base de datos.
- `docs/`: documentación académica y técnica.
- `evidencias/`: evidencias auténticas de planificación, desarrollo, pruebas y aprobaciones.

## Documentación
- `docs/01_control_hitos_linea_base/`: hitos, alcance, cronograma, costos y seguimiento del valor ganado.
- `docs/02_gestion_cambios/`: solicitudes, análisis, decisiones y trazabilidad de cambios.
- `docs/03_PMV/`: definición del primer PMV y requisitos priorizados.
- `docs/04_pruebas/`: estrategia, casos y resultados de pruebas.
- `docs/05_actas/`: actas reales de revisión y aprobación.
- `docs/PA3/`: informe del Producto Académico N.° 3.

## Flujo de trabajo
1. Registrar tareas y defectos como GitHub Issues.
2. Asociar Issues a hitos (Milestones) y al tablero del proyecto.
3. Crear ramas `feature/<issue>-descripcion` o `fix/<issue>-descripcion`.
4. Abrir Pull Requests y vincular Issues con `Closes #<número>`.
5. Ejecutar pruebas y revisión por pares antes de integrar.
6. Registrar cambios de alcance, cronograma o costos mediante una CR antes de actualizar la línea base.

## Seguridad y privacidad
- No subir contraseñas, tokens, claves ni archivos `.env`.
- No incluir datos personales, historias clínicas ni capturas identificables de pacientes.
- Utilizar datos ficticios o anonimizados para desarrollo y pruebas.
- La configuración actual de Docker utiliza PostgreSQL 16; la documentación debe mantener esa versión salvo cambio técnico aprobado.

## Convención de commits
- `feat:` nueva funcionalidad; `fix:` corrección; `docs:` documentación.
- `test:` pruebas; `refactor:` refactorización; `chore:` configuración.

