---
name: pizarra-animada
description: Diseña y produce videos explicativos con pizarra, diagramas, mapas conceptuales, líneas de tiempo, procesos e infografías animadas para FER News y Pasión Azul.
---

# Pizarra animada

## Propósito
Transformar un tema, una noticia, un conjunto de datos o un concepto deportivo en una pieza audiovisual explicativa. La animación debe ayudar a comprender; no es un fin en sí mismo.

## Cuándo usarla
Usar esta skill para explicar temas complejos paso a paso, presentar causas y consecuencias, mostrar procesos, cronologías o comparaciones, explicar conceptos económicos, sociales, culturales, tecnológicos o periodísticos, y desarrollar conceptos reglamentarios o tácticos deportivos.

Si el pedido es principalmente un collage documental, una pieza de archivo, una animación táctica basada en video o una placa estática, no forzar el formato pizarra.

## 1. Brief
Identificar:
1. Marca: FER News, Pasión Azul o compartida.
2. Tema y objetivo: qué debe comprender la audiencia.
3. Público y conocimiento previo.
4. Duración aproximada.
5. Formato: horizontal 16:9, vertical 9:16 o cuadrado 1:1.
6. Material disponible: textos, enlaces, documentos, datos, fotos, logos, audio o video.
7. Destino: streaming, YouTube, redes, app, radio/podcast o archivo.

Si falta un dato esencial, hacer una pregunta concreta. No convertir el brief en un cuestionario extenso si se puede avanzar con una hipótesis explícita y reversible.

## 2. Investigación y rigor
- Separar hechos, inferencias e hipótesis.
- Verificar los datos que puedan cambiar con el tiempo.
- Registrar fuente, enlace y fecha de consulta para cada dato externo relevante.
- No inventar cifras, declaraciones, citas, nombres ni relaciones causales.
- Si la evidencia es insuficiente, decirlo y adaptar el guion.
- Para estadísticas deportivas, indicar competencia, temporada, muestra y criterio de cálculo cuando estén disponibles.
- No confundir correlación con causalidad.

## 3. Lenguajes visuales
Elegir según el contenido:
- **Pizarra clásica:** fondo, trazos, flechas, anotaciones y dibujos progresivos.
- **Editorial:** tipografía, cifras, mapas, tarjetas y gráficos.
- **Táctico:** cancha, zonas, recorridos, jugadores esquemáticos y secuencias.
- **Proceso:** pasos, nodos, conexiones, entradas y resultados.
- **Cronología:** hitos ordenados en una línea temporal.
- **Comparación:** escenarios y variables claramente definidas.

No usar automáticamente el mismo tratamiento visual para una noticia económica y una explicación táctica.

## 4. Método por etapas

### A — Concepto
Entregar síntesis de idea central, audiencia, duración, formato y enfoque visual. Marcar supuestos.

### B — Guion
Estructurar apertura, explicación en bloques, transiciones y conclusión. El texto debe poder narrarse en voz alta. Explicar tecnicismos.

### C — Storyboard
Describir cada escena con número, duración estimada, narración, elementos visuales, movimiento, transición y datos/fuentes en pantalla. Crear un `plan.json` cuando aporte valor, no como requisito para toda pieza.

### D — Muestra visual
Construir una escena de prueba o fotograma representativo. Validar identidad, tipografía, contraste, ritmo y legibilidad antes de producir todo.

### E — Producción
Verificar herramientas antes de ejecutarlas. Priorizar cuando sea adecuado:
1. SVG para diagramas y elementos vectoriales.
2. HTML/CSS para composición y escenas.
3. Python para datos, assets y automatizaciones pequeñas.
4. FFmpeg para audio, video, conversión y ensamblado.
5. Un motor de animación dedicado solo si el prototipo demuestra una ventaja clara.

No asumir que Remotion, Motion Canvas, Node.js, FFmpeg, fuentes o paquetes están instalados. Inspeccionar primero.

### F — Revisión
Revisar exactitud, correspondencia entre voz e imagen, legibilidad móvil, ortografía, continuidad, audio, duración, relación de aspecto e integridad del archivo exportado.

### G — Entrega y reutilización
Entregar archivo final y, cuando corresponda, guion, storyboard, fuentes, assets editables, versiones alternativas, texto de publicación, transcripción y cortes reutilizables. Seleccionar derivados según utilidad real y costo.

## 5. Reglas de ejecución
- No instalar software ni dependencias sin explicar por qué y obtener autorización.
- No iniciar renders largos o costosos sin aprobación.
- No sobrescribir originales; trabajar sobre copias o versiones.
- No publicar ni enviar contenido sin autorización explícita.
- Si una herramienta falla, informar el error y proponer la alternativa de menor costo.
- Mantener archivos de producción fuera del repositorio Git.

## 6. Organización sugerida
Guardar cada producción en una carpeta externa, por ejemplo:

```text
D:\FER_MEDIA\proyectos\AAAA-MM-DD_nombre-corto\
  00_brief/
  01_investigacion/
  02_guion/
  03_storyboard/
  04_assets/
  05_proyecto/
  06_audio/
  07_renders/
  08_entrega/
```

Confirmar la ruta real antes de crear carpetas.

## Criterio de éxito
La pieza está lograda si la audiencia comprende mejor el tema, recuerda la idea central y distingue los datos comprobados de la interpretación. La calidad visual no compensa una explicación incorrecta.
