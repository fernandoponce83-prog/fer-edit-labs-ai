# Instalación y ejecución local

## Rutas confirmadas

- Repositorio: `C:\Users\nando\FER_EDIT_LABS_AI`.
- Producción: `C:\Users\nando\FER_MEDIA`.
- Proyecto de prueba: `C:\Users\nando\FER_MEDIA\prueba-vertical`.

No asumir que existe una unidad D:. Confirmar rutas antes de crear carpetas.

## Herramientas confirmadas

- OpenCode CLI 2.6.7.
- Node.js 26.15.1.
- npm 11.21.3. En PowerShell invocar `npm.cmd` y `npx.cmd` para evitar el bloqueo de `npm.ps1`.
- Git 2.56.1.windows.2.
- FFmpeg 9.1 Essentials.
- HyperFrames inicializado en el proyecto de prueba.

## Actualizar el repositorio

```powershell
cd C:\Users\nando\FER_EDIT_LABS_AI
git status
git pull
```

Revisar cambios locales antes de actualizar.

## Abrir OpenCode para administrar el sistema

```powershell
cd C:\Users\nando\FER_EDIT_LABS_AI
opencode
```

## Abrir OpenCode para producir un video

```powershell
cd C:\Users\nando\FER_MEDIA\prueba-vertical
opencode
```

## HyperFrames

Desde la carpeta del proyecto:

```powershell
npx.cmd hyperframes --help
npx.cmd hyperframes preview
npx.cmd hyperframes render
```

La vista previa local utiliza un servidor localhost. La URL puede incluir una clave de sesión: no compartirla ni guardarla en Git.

## Telemetría

El usuario solicitó desactivar la telemetría de HyperFrames. Comando informado por la herramienta:

```powershell
npx.cmd hyperframes telemetry disable
```

Si no está disponible desde la carpeta actual, consultar la ayuda de la versión instalada. También puede utilizarse `HYPERFRAMES_NO_TELEMETRY=1` en el entorno cuando corresponda.

## Reglas de instalación

- Ejecutar instalaciones desde PowerShell después de revisar y autorizar el comando.
- Preferir dependencias locales por proyecto.
- No instalar Remotion ni paquetes de bibliotecas pendientes hasta justificar su necesidad.
- Revisar scripts y evaluaciones de seguridad antes de ejecutarlos.
- Registrar versiones, ubicación, licencia y forma de desinstalación.
- No guardar tokens, claves ni URL privadas en el repositorio.
