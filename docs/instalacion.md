# Configuración local

## Enfoque
No instalar todo de antemano. Primero inspeccionar el equipo y el proyecto concreto.

Herramientas posibles:
- Git para clonar y versionar.
- OpenCode para trabajar con las skills.
- Python y FFmpeg cuando la producción los requiera.
- Node.js únicamente si se adopta una herramienta que lo necesite.

## Clonar
En PowerShell:

```powershell
git clone https://github.com/fernandoponce83-prog/fer-edit-labs-ai.git
cd fer-edit-labs-ai
```

## Abrir OpenCode
Desde la carpeta del repositorio:

```powershell
opencode
```

La skill inicial se encuentra en `.opencode/skills/pizarra-animada/SKILL.md`. Se puede invocar como `@pizarra-animada` si la versión/configuración de OpenCode lo admite.

## Verificar herramientas

```powershell
git --version
python --version
ffmpeg -version
node --version
```

Que un comando no esté disponible no implica que haya que instalarlo inmediatamente. Evaluar primero necesidad y alternativas.

## Archivos y seguridad
No guardar medios pesados, modelos, cachés ni renders en el repositorio. Usar una carpeta externa y confirmar la ruta real. No subir claves API, tokens ni contraseñas; mantener secretos en variables de entorno locales. Revisar cambios antes de commit o push.
