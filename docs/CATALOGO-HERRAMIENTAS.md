# Catálogo de herramientas

Este documento indica qué herramienta cumple cada función y desde dónde se ejecuta.

## Capas del sistema

| Capa | Herramienta | Dónde se ejecuta | Responsabilidad |
|---|---|---|---|
| Administración | PowerShell | Windows | Instalar, actualizar, diagnosticar, administrar rutas y Git |
| Coordinación | OpenCode | Terminal/desktop, abierto en el proyecto | Interpretar pedidos, consultar skills, generar código y coordinar |
| Modelo | DeepSeek, Claude u otro habilitado | Proveedor configurado en OpenCode o aplicación correspondiente | Razonamiento, planificación y generación |
| Procedimientos | OpenCode skills | Skills locales del proyecto o globales | Instrucciones especializadas |
| Composición | HyperFrames | CLI local y Studio en navegador | Componer HTML/CSS/JS y renderizar video |
| Motion React | Remotion | Proyecto Node.js dedicado | Animaciones React cuando sean necesarias |
| Postproducción | FFmpeg | Línea de comandos local | Conversión, recorte, audio, mux y codificación |
| Revisión | Navegador/HyperFrames Studio | Navegador local | Previsualizar y revisar proyectos |

## Estado confirmado del equipo

- OpenCode CLI 2.6.7.
- Node.js 26.15.1.
- npm 11.21.3; en PowerShell usar `npm.cmd` y `npx.cmd`.
- Git 2.56.1.windows.2.
- FFmpeg 9.1 Essentials.
- Repositorio: `C:\Users\nando\FER_EDIT_LABS_AI`.
- Producción: `C:\Users\nando\FER_MEDIA`.
- Proyecto HyperFrames: `C:\Users\nando\FER_MEDIA\prueba-vertical`.
- HyperFrames Studio se abrió en localhost. La URL con clave de sesión es privada.
- Se instalaron seis skills globales de HyperFrames; confirmar reconocimiento desde OpenCode antes de depender de ellas.

## HyperFrames

Motor inicial para videos explicativos, gráficos, títulos, composiciones 2D y escenas web animadas.

Desde la carpeta del proyecto, comprobar los comandos disponibles y utilizar:

```powershell
npx.cmd hyperframes --help
npx.cmd hyperframes preview
npx.cmd hyperframes render
```

Usar los comandos admitidos por la versión instalada. No renderizar una producción extensa sin revisar antes la composición.

## Remotion

No está confirmado como instalado. Incorporarlo únicamente si Opus Motion Library o Video Shotcraft justifican un flujo basado en React. Instalar dependencias dentro de un proyecto aislado, no globalmente.

## FFmpeg

Disponible como comando `ffmpeg`. Utilizarlo para operaciones auxiliares y codificación. No asumir que todo proceso se acelera por GPU: verificar encoder y soporte antes de configurar NVENC.

## Modelos y límites

- DeepSeek no es requisito para instalar ni ejecutar programas desde PowerShell.
- Claude Free en la aplicación web no equivale a Claude Code ni garantiza acceso desde OpenCode.
- La disponibilidad y los límites dependen del proveedor y del método de conexión.
- El modelo genera instrucciones y código; HyperFrames, Remotion y FFmpeg ejecutan las operaciones técnicas.

## Política de incorporación

Antes de instalar una herramienta nueva, documentar necesidad concreta, alternativa existente, tamaño/dependencias, ubicación, impacto en RAM/VRAM/SSD, licencia y método de desinstalación.
