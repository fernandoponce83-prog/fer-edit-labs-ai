# FER Edit Labs AI

Sistema modular de producción audiovisual asistida por IA para FER News y Pasión Azul.

## Propósito
Convertir ideas, noticias, datos, historias y material deportivo en piezas audiovisuales verificables, editables y reutilizables: videos explicativos, animaciones, infografías, análisis tácticos, piezas documentales y contenidos para radio, streaming, redes, app y archivo.

## Arquitectura operativa
- **PowerShell:** administración del equipo, instalaciones, dependencias, Git y diagnósticos.
- **OpenCode:** agente coordinador. Interpreta pedidos, consulta skills, genera código y orquesta herramientas.
- **Modelos:** DeepSeek, Claude u otros proveedores disponibles. El modelo razona y genera; no es el motor de render.
- **Skills:** procedimientos especializados que orientan al agente. No instalan por sí solas todos los programas.
- **Motores:** HyperFrames como primera opción para composición HTML/CSS/JS y render; Remotion solo cuando una necesidad concreta lo justifique; FFmpeg para operaciones audiovisuales.
- **Navegador:** previsualización y control visual de proyectos locales.

## Estructura del repositorio
- `.opencode/skills/`: skills propias y adaptadas.
- `.opencode/agents/`: agentes especializados, cuando se definan.
- `brands/`: identidad y criterios de FER News y Pasión Azul.
- `docs/`: arquitectura, catálogo de herramientas, selección de skills, flujos e instalación.
- `scripts/`: automatizaciones livianas y reproducibles.
- `presets/`: formatos, parámetros y plantillas.
- `REGLAS.md`: reglas generales editoriales, técnicas y de seguridad.

## Separación de entornos
1. **GitHub** conserva documentación, skills, plantillas, scripts y código liviano.
2. **Equipo local** conserva programas, dependencias, cachés, fuentes, medios, proyectos y renders.
3. **OpenCode** se abre desde el repositorio o desde el proyecto de producción, según la tarea.

Ruta local confirmada del repositorio: `C:\Users\nando\FER_EDIT_LABS_AI`.
Carpeta local de producción: `C:\Users\nando\FER_MEDIA\`.

No subir videos, audios, renders, modelos, datasets, credenciales ni claves al repositorio.

## Documentos principales
- [Catálogo de herramientas](docs/CATALOGO-HERRAMIENTAS.md)
- [Selección de skills](docs/SELECCION-DE-SKILLS.md)
- [Flujos de trabajo](docs/FLUJOS-DE-TRABAJO.md)
- [Instalación y ejecución](docs/INSTALACION-Y-EJECUCION.md)

## Principios
- Menos ruido, más contexto.
- Primero precisión editorial; después tratamiento visual.
- Reutilizar activos existentes antes de instalar o comprar.
- Elegir la herramienta por la necesidad, no al revés.
- Evitar motores duplicados y dependencias globales innecesarias.
- Ninguna publicación, gasto, sobrescritura o eliminación sin autorización.
