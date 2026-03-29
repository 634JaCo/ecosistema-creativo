# Guía de Implementación del Ecosistema Creativo (Windows 11)

Esta guía te mostrará cómo montar la infraestructura base en tu ASUS TUF Gaming F15 con Windows 11, utilizando n8n en Docker y Claude Code a través de Ollama.

## Paso 1: Preparar la Estructura de Carpetas

1. Abre tu terminal (PowerShell o Git Bash) en Windows.
2. Navega a tu carpeta de usuario y crea la estructura base:
   ```powershell
   cd C:\Users\TU_USUARIO
   mkdir ecosistema-creativo
   cd ecosistema-creativo
   ```
3. Extrae el archivo ZIP que te he proporcionado (o copia las carpetas) dentro de `ecosistema-creativo`. Deberías tener esta estructura:
   - `CLAUDE.md`
   - `skills/` (con todas las subcarpetas de skills)
   - `workflows/` (con los archivos JSON)
   - `docs/`

## Paso 2: Personalizar tu ADN Creativo

1. Abre el archivo `CLAUDE.md` con tu editor de texto preferido (VS Code, Notepad, etc.).
2. Modifica la **Voz**, **Tono** y **Estilo Visual** para que coincidan exactamente con tu marca o la de tu agencia.
3. Este archivo es crucial: Claude Code lo leerá cada vez que ejecute un skill.

## Paso 3: Configurar n8n en Docker

Dado que ya tienes n8n en Docker, asegúrate de que el contenedor tenga acceso a tu red local (host) para poder comunicarse con Ollama y ejecutar comandos en tu máquina.

1. Si usas Docker Compose, asegúrate de tener algo similar a esto en tu `docker-compose.yml`:
   ```yaml
   services:
     n8n:
       image: docker.n8n.io/n8n/n8n
       ports:
         - "5678:5678"
       environment:
         - N8N_HOST=localhost
         - N8N_PORT=5678
         - N8N_PROTOCOL=http
         - NODE_ENV=production
         - WEBHOOK_URL=http://localhost:5678/
         - GENERIC_TIMEZONE=America/Bogota # Cambia a tu zona horaria
       volumes:
         - n8n_data:/home/node/.n8n
         # MUY IMPORTANTE: Montar la carpeta del ecosistema para que n8n pueda verla
         - C:\Users\TU_USUARIO\ecosistema-creativo:/data/ecosistema-creativo
   ```

2. Para que n8n pueda ejecutar comandos en tu máquina Windows desde dentro del contenedor Docker, la forma más segura es usar un webhook inverso o asegurarse de que n8n tiene acceso a SSH hacia tu host. Sin embargo, para empezar rápido, puedes usar la integración nativa de n8n con Ollama (vía red) y usar **Manus Desktop** para la ejecución local.

## Paso 4: Importar los Workflows a n8n

1. Abre n8n en tu navegador (`http://localhost:5678`).
2. Ve a **Workflows** > **Add Workflow**.
3. Haz clic en el menú de los tres puntos (arriba a la derecha) > **Import from File**.
4. Selecciona los archivos JSON de la carpeta `workflows/`:
   - `01_workflow_maestro.json`
   - `02_tendencias_24_7.json`
   - `03_pipeline_creativo.json`

## Paso 5: Conectar n8n con Ollama Local

1. En n8n, abre el workflow `02_tendencias_24_7.json`.
2. Haz doble clic en el nodo **Ollama - Análisis de Tendencias**.
3. En **Credential to connect with**, crea una nueva credencial.
4. En **Base URL**, ingresa la IP de tu máquina host. Como n8n está en Docker, normalmente es `http://host.docker.internal:11434` o la IP local de tu PC (ej. `http://192.168.1.X:11434`).
5. Asegúrate de que Ollama esté corriendo en Windows. Puedes probarlo abriendo tu navegador en `http://localhost:11434` (debería decir "Ollama is running").
6. En el nodo, selecciona el modelo `gsxr/one`.

## Paso 6: Ejecutar Claude Code con Manus Desktop

Dado que el proceso para abrir Claude Code en tu máquina es:
1) `ollama launch claude --config`
2) `gsxr/one`
3) `yes`
4) `Yes, I trust this folder`

**La mejor forma de orquestar esto es usando Manus Desktop:**

1. Abre **Manus Desktop**.
2. En la barra de chat, asegúrate de tener seleccionada la opción **My Computer**.
3. Escribe un prompt como este:
   > "Abre mi terminal en la carpeta C:\Users\TU_USUARIO\ecosistema-creativo. Ejecuta 'ollama launch claude --config', selecciona 'gsxr/one' y acepta los prompts de confianza. Luego, pídele a Claude Code que ejecute el skill /brief para la idea: 'crear un video sobre automatización'."
4. Manus Desktop se encargará de interactuar con la terminal, presionar "yes" cuando sea necesario y pasarle el contexto a Claude Code.

## Resumen del Flujo de Trabajo Diario

1. **Ideación Automática:** El workflow de n8n `02_tendencias_24_7` corre solo cada 6 horas y te guarda un archivo Markdown con las tendencias.
2. **Creación:** Abres Manus Desktop, le pides que lea las tendencias y que inicie Claude Code para generar los guiones y storyboards.
3. **Ejecución:** Usas Manus Desktop para navegar a Midjourney/Draftly y generar los assets visuales basados en los prompts del storyboard.

¡Con esta estructura, ya tienes la base de tu agencia autónoma funcionando en tu ASUS!
