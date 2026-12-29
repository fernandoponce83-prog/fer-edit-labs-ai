# Selección de skills

## Principio

La persona describe el resultado. OpenCode clasifica la tarea, consulta el catálogo y selecciona una skill principal. Puede sumar skills auxiliares si sus funciones son complementarias. Si la selección no es evidente, explica las opciones y pide una aclaración concreta.

Una skill contiene procedimientos e instrucciones para el agente. No es por sí sola un motor de render, una API ni una garantía de que sus dependencias estén instaladas.

## Matriz inicial

| Necesidad | Skill | Motor preferido | Estado/observación |
|---|---|---|---|
| Explicar conceptos, procesos o datos | pizarra-animada | HyperFrames | Skill propia existente |
| Reels y explicadores animados | Claude Animation Skills | HyperFrames / HTML, SVG, GSAP | Pendiente; adaptar para Windows/OpenCode |
| Composición web animada | hyperframes | HyperFrames | Skill global instalada |
| Comandos y render | hyperframes-cli | HyperFrames CLI | Skill global instalada |
| Componentes y patrones | hyperframes-registry | HyperFrames | Skill global instalada |
| Preparar medios | media-use | Según proyecto | Revisar dependencias |
| Analizar video de referencia | reverse-any-video | Según tarea | No implica copiar material protegido |
| Muestreo de estilo | style-sampling | Según tarea | Usar referencias autorizadas |
| Motion graphics y títulos React | Opus Motion Library | Remotion | Pendiente de evaluar |
| Recetas de planos cinematográficos | Video Shotcraft | Remotion | Pendiente; se solapa parcialmente con Opus Motion |
| Estilos cinematográficos generativos | Lemo Opuscar | Su stack documentado | Pendiente; afinado para Claude Opus |

## Reglas de selección

1. Elegir una skill principal por tarea.
2. Añadir una auxiliar solo si cubre una etapa distinta y necesaria.
3. Evitar skills que controlen el mismo motor o modifiquen los mismos archivos.
4. Preferir el motor instalado cuando alcance.
5. No instalar dependencias sugeridas por una skill sin revisar el proyecto y pedir autorización.
6. No asumir que una skill de Claude Code funciona sin cambios en OpenCode.
7. Adaptar las instrucciones en `.opencode/skills/<nombre>/SKILL.md`, conservando procedencia y licencia.
8. Si OpenCode no identifica una skill, comprobar ubicación, frontmatter y compatibilidad.

## Cómo pedir una producción

> Prepará un video vertical para FER News sobre [tema]. Investigá y verificá los datos, proponé guion y storyboard, elegí la skill visual adecuada y usá HyperFrames si alcanza. No instales dependencias ni hagas el render final sin mostrarme una muestra.

Pedido explícito:

> Usá pizarra-animada para la estructura, Claude Animation Skills para el lenguaje visual y HyperFrames para composición y render. Si alguna instrucción no es compatible con OpenCode, adaptala sin alterar el contenido original.

## Antes de ejecutar

OpenCode debe informar skill principal y auxiliares, motor y comandos, archivos que modificará, dependencias disponibles/faltantes, riesgos y punto de aprobación.

No marcar una skill como instalada hasta verificar sus archivos y probar que OpenCode la reconoce.
