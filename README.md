# Ecosistema Creativo Autónomo

Sistema integral de producción creativa con IA, orquestado por **n8n** y **Manus AI Desktop**, con **Claude Code** (vía Ollama gsxr/one), **OpenCode** y **Ollama** como motores de ejecución.

## Estructura del Proyecto

```
ecosistema-creativo/
├── CLAUDE.md                          # ADN de marca (voz, estilo, reglas)
├── README.md                          # Este archivo
├── skills/                            # Skills del pipeline creativo
│   ├── brief/prompt.md                # /brief - The Planner
│   ├── trends/prompt.md               # /trends - The Scout
│   ├── concept/prompt.md              # /concept - The Creative Director
│   ├── script/prompt.md               # /script - The Scriptwriter
│   ├── art-direction/prompt.md        # /art-direction - The Art Director
│   ├── storyboard/prompt.md           # /storyboard - The Storyboarder
│   ├── generate/prompt.md             # /generate - The Producer
│   ├── assemble/prompt.md             # /assemble - The Editor
│   ├── publish/prompt.md              # /publish - The Social Manager
│   └── repurpose/prompt.md            # /repurpose - The Content Multiplier
├── workflows/                         # Workflows de n8n (importar como JSON)
│   ├── 01_workflow_maestro.json       # Router central de tareas
│   ├── 02_tendencias_24_7.json        # Análisis automático cada 6h
│   └── 03_pipeline_creativo.json      # Pipeline completo: idea → arte
└── docs/
    └── guia_implementacion_windows.md # Guía paso a paso para Windows 11
```

## Pipeline Creativo

```
/brief → /trends → /concept → /script → /art-direction → /storyboard → /generate → /assemble → /publish → /repurpose
```

## Inicio Rápido

1. Copia esta carpeta a `C:\Users\TU_USUARIO\ecosistema-creativo\`
2. Personaliza el archivo `CLAUDE.md` con tu identidad de marca
3. Importa los workflows JSON en tu n8n local
4. Configura la conexión de n8n con Ollama (`http://host.docker.internal:11434`)
5. Abre Manus Desktop y pídele que ejecute Claude Code con el skill `/brief`
