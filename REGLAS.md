# Reglas generales de FER Edit Labs AI

## Identidad y destino
Antes de producir, identificar la marca principal: FER News, Pasión Azul o compartida. Si una pieza sirve a ambas, separar los elementos compartidos de los que deben adaptarse.

## Criterio editorial
- Priorizar claridad, contexto y precisión.
- Distinguir hechos comprobados, inferencias e hipótesis.
- No inventar nombres, cifras, declaraciones, estadísticas, fuentes ni escenas.
- En temas actuales, verificar vigencia y registrar fuentes y fecha de consulta.
- En deportes, diferenciar dato oficial, observación del video y lectura táctica.
- No presentar una interpretación como un hecho.

## Selección de agente, modelo, skill y motor
- OpenCode es el entorno coordinador; el modelo configurado interpreta y genera instrucciones/código.
- No confundir modelo de IA con skill, programa o motor de renderizado.
- Consultar `docs/CATALOGO-HERRAMIENTAS.md` y `docs/SELECCION-DE-SKILLS.md` antes de elegir herramientas.
- Usar la skill más específica; combinar skills solo cuando sus responsabilidades sean complementarias.
- Preferir HyperFrames para composición HTML/CSS/JS y render, salvo que la tarea justifique otro motor.
- No introducir Remotion solo porque una biblioteca lo use: inspeccionar su alcance y dependencias.
- Si una skill no está disponible para OpenCode, adaptarla a `.opencode/skills/<nombre>/SKILL.md`; no asumir compatibilidad automática.
- Si el modelo no puede ejecutar o razonar bien una tarea, dividirla o proponer otro modelo disponible. No afirmar que Claude Code está incluido en Claude Free.

## Narrativa y diseño
- Toda pieza debe tener una idea central y una progresión comprensible.
- Diseñar primero la jerarquía de información y luego el movimiento.
- Mantener tipografía legible, contraste suficiente y composición limpia.
- No deformar escudos, logotipos, fotografías ni marcas.
- Evitar efectos decorativos que no ayuden a explicar.

## Producción y recursos
- Inspeccionar el entorno antes de usar herramientas.
- Reutilizar recursos existentes antes de instalar o comprar.
- No guardar videos, audios, renders, modelos ni datasets en GitHub.
- No instalar dependencias globales si alcanza con un entorno aislado.
- Registrar las dependencias reales de cada proyecto.
- Ejecutar instalaciones y comandos de sistema desde PowerShell; ejecutar tareas de código desde OpenCode cuando sea apropiado; ejecutar el render con el motor documentado.
- No exponer claves de sesión, tokens, URLs privadas ni variables secretas en capturas, repositorios o prompts compartidos.

## Aprobaciones
Solicitar aprobación antes de cerrar un guion factual o sensible, producir el storyboard definitivo, iniciar renders costosos, publicar, enviar, sobrescribir o borrar archivos.

## Control de calidad
Comprobar contenido, ortografía, cifras, fuentes, sincronía, audio, legibilidad, identidad de marca, formato y archivo final. No declarar terminado un trabajo que no fue inspeccionado.
