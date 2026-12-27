<p align="center">
  <img src="https://www.atlascloud.ai/logo.svg" alt="Atlas Cloud" width="80" />
</p>

<h1 align="center">Atlas Cloud MCP Server</h1>

<p align="center">
  <a href="https://www.npmjs.com/package/atlascloud-mcp"><img src="https://img.shields.io/npm/v/atlascloud-mcp.svg?style=flat&colorA=18181B&colorB=28CF8D" alt="npm version" /></a>
  <a href="https://www.npmjs.com/package/atlascloud-mcp"><img src="https://img.shields.io/npm/dm/atlascloud-mcp.svg?style=flat&colorA=18181B&colorB=28CF8D" alt="npm downloads" /></a>
  <a href="https://www.npmjs.com/package/atlascloud-mcp"><img src="https://img.shields.io/npm/l/atlascloud-mcp?style=flat&colorA=18181B&colorB=28CF8D" alt="license" /></a>
  <a href="https://github.com/AtlasCloudAI/mcp-server"><img src="https://img.shields.io/github/stars/AtlasCloudAI/mcp-server?style=flat&colorA=18181B&colorB=28CF8D" alt="github stars" /></a>
  <a href="https://www.tensorblock.co/mcp/servers/github-atlascloudai-mcp-server-b833c8e1"><img src="https://mcp-index.tensorblock.co/v1/servers/github-atlascloudai-mcp-server-b833c8e1/badge.svg" alt="Indexed on TensorBlock MCP Index" /></a>
</p>

<p align="center">
  <a href="../README.md">English</a> | <a href="./README.zh-CN.md">中文</a> | <a href="./README.ja.md">日本語</a> | <a href="./README.ko.md">한국어</a> | Español | <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  Usa los más de 300 modelos de imagen / vídeo / LLM de <a href="https://www.atlascloud.ai?utm_source=github&utm_campaign=mcp-server">Atlas Cloud</a> en Claude Code, Codex, Gemini CLI, Cursor, Cline y muchos más. Genera imágenes, vídeos y chatea mediante herramientas MCP estándar.
</p>

<p align="center">
  <a href="https://www.atlascloud.ai/console/api-keys?utm_source=github&utm_campaign=mcp-server"><b>→ Consigue tu API key gratuita de Atlas Cloud</b></a> · más de 300 modelos · compatible con OpenAI
</p>

---

## Modelos compatibles

<!-- ATLAS-MODELS:START lang=es campaign=mcp-server -->
<!-- ⚠️ Auto-generated from the live model catalog by AtlasCloudAI/.github/scripts/update-models-readme.mjs — do not edit by hand. -->
- 🎬 **Vídeo** (290) — Seedance 2.5 Flash · Seedance 2.5 · Bach 1.0 Pro · MiniMax H3 Max · MiniMax H3 Fast · Gemini Omni 1.1 Flash
- 🎨 **Imagen** (155) — MiniMax H3-Image Highspeed · MiniMax H3-Image · GPT Image 2.6 Sunburst · GPT Image 2.6 Flare
- 🧊 **3D** (14) — Seed3D 2.0 · Tripo H3.1 · Hunyuan 3D Rapid · Hunyuan 3D Pro
- 💬 **LLM** (70) — MiMo V2.6 Pro · MiMo V2.6 Flash · MiMo V2.6 Pro Ultraspeed · Ergo 1.0
- 🔊 **Audio (TTS · Música · ASR)** (21) — Seed Audio 1.0 · MiniMax Speech 2.6 Turbo · MiniMax Speech 2.6 HD · xAI TTS v1

- 📚 **Explora más** — [los 610 modelos en vivo »](https://www.atlascloud.ai/models?utm_source=github&utm_campaign=mcp-server)
<!-- ATLAS-MODELS:END -->

> 🎬 **Modelos de vídeo más recientes** — Seedance 2.5 · Kling 4.0 · Wan 3.0 · Kling Video O3.


## Contenido

- [Qué puedes hacer](#qué-puedes-hacer)
- [Inicio rápido](#inicio-rápido)
- [Herramientas disponibles](#herramientas-disponibles)
- [Ejemplos de uso](#ejemplos-de-uso)
- [Comentarios](#comentarios)
- [Más herramientas de Atlas Cloud](#más-herramientas-de-atlas-cloud)
- [Licencia](#licencia)

## Qué puedes hacer

Pídeselo a tu asistente de IA en lenguaje natural: él descubre el modelo adecuado, construye los parámetros y envía la tarea:

- 🎨 **"Crea una imagen destacada para esta entrada de blog"** — texto-a-imagen con Nano Banana Pro, GPT Image 2, Flux 2, Seedream, Imagen…
- 🎬 **"Convierte esta foto de producto en un anuncio de 5 segundos"** — imagen-a-vídeo con Seedance 2.5, Kling 3, Kling Video O3, Veo 3.1…
- 🧊 **"Crea un modelo 3D a partir de esta foto"** — imagen-a-3D / texto-a-3D con Hunyuan 3D (salida GLB/OBJ/USDZ)
- 🔊 **"Lee este guion en voz alta"** — texto-a-voz con Seed Audio, ElevenLabs, xAI TTS
- 🎞️ **"Convierte este guion en un storyboard de 6 planos"** — encadena LLM → imagen → vídeo dentro de una sola conversación
- ✏️ **"Edita esta imagen — añade un sombrero"** — sube un archivo local y luego ejecuta un modelo de edición de imagen
- 💸 **"¿Cuánto crédito me queda y cuánto he gastado este mes?"** — consulta el saldo, el uso y el desglose de costes
- 💬 **"Resume este PDF con DeepSeek"** — chat LLM compatible con OpenAI con Claude, GPT, DeepSeek, Qwen, GLM…

Por debajo: descubrimiento de modelos, esquemas de parámetros dinámicos por modelo (validados antes de cada solicitud, de modo que los parámetros inválidos fallan de inmediato sin gastar créditos, además de un indicador `dry_run` en cada herramienta de generación que muestra el cuerpo exacto de la solicitud sin enviarla), carga de medios, generación rápida en un paso, saldo y uso de la cuenta, y búsqueda en la documentación, todo expuesto como herramientas MCP estándar (consulta [Herramientas disponibles](#herramientas-disponibles)).

## Inicio rápido

### Servidor alojado: sin clave de API, sin instalar nada

Apunta tu cliente a nuestro servidor MCP alojado e inicia sesión una vez en el navegador. No hay nada que instalar ni ninguna clave que crear o pegar, y las generaciones se cobran a la cuenta de Atlas Cloud con la que inicies sesión.

**Endpoint:** `https://mcp.atlascloud.ai/mcp`

**Claude Code**

```bash
claude mcp add --transport http --scope user atlas-cloud https://mcp.atlascloud.ai/mcp
```

Omite `--scope user` para añadirlo solo al proyecto actual. Añadir el servidor no inicia la sesión: después ejecuta `/mcp` dentro de Claude Code y sigue las indicaciones del navegador.

También puedes añadirlo directamente a `.mcp.json`:

```json
{
  "mcpServers": {
    "atlas-cloud": {
      "type": "http",
      "url": "https://mcp.atlascloud.ai/mcp"
    }
  }
}
```

Aquí `type` es obligatorio: sin él, Claude Code interpreta la entrada como un servidor stdio y la omite.

**ChatGPT y Codex**

Instala el plugin, que incluye este servidor junto con nuestras Skills:

```bash
codex plugin marketplace add AtlasCloudAI/atlas-cloud-plugin
codex plugin add atlas-cloud@atlas-cloud
codex mcp login atlas-cloud
```

En la aplicación de escritorio de ChatGPT: **Configuración → Plugins → Añadir → Añadir marketplace de plugins**, con el origen `AtlasCloudAI/atlas-cloud-plugin`; luego abre **Atlas Cloud** e instálalo.

**VS Code**

En `.vscode/mcp.json`:

```json
{
  "servers": {
    "atlas-cloud": {
      "type": "http",
      "url": "https://mcp.atlascloud.ai/mcp"
    }
  }
}
```

**Otros clientes MCP**

La mayoría recibe el endpoint bajo una clave `mcpServers`. Los nombres exactos de los campos varían entre clientes —algunos exigen indicar el transporte de forma explícita y otros lo deducen de la URL—, así que consulta la documentación MCP de tu cliente.

La autenticación es OAuth 2.1: el cliente se registra solo, abre el navegador una vez y queda autorizado a partir de ahí. En esta ruta no interviene ninguna clave de API.

---

¿Prefieres ejecutar el servidor en tu propia máquina, con tu propia clave de API? El resto de esta sección cubre justamente eso.

### Requisitos previos

- Node.js >= 18
- API Key de Atlas Cloud — [Consíguela gratis en atlascloud.ai](https://www.atlascloud.ai/console/api-keys?utm_source=github&utm_campaign=mcp-server)

Consulta [`.env.example`](./.env.example) para conocer la variable de entorno que debes configurar.

### Agentes CLI (instalación en una línea)

La vía más rápida: estos agentes de programación con IA añaden el servidor con un solo comando:

```bash
# Claude Code
claude mcp add atlascloud -- npx -y atlascloud-mcp

# OpenAI Codex CLI
codex mcp add atlascloud -- npx -y atlascloud-mcp

# Gemini CLI
gemini mcp add atlascloud -- npx -y atlascloud-mcp

# Goose CLI
goose mcp add atlascloud -- npx -y atlascloud-mcp
```

> Configura primero la variable de entorno `ATLASCLOUD_API_KEY` en tu shell.

### IDEs, editores y extensiones (configuración JSON)

Añade lo siguiente a la configuración MCP de tu cliente — funciona con todos los clientes compatibles con MCP:

```json
{
  "mcpServers": {
    "atlascloud": {
      "command": "npx",
      "args": ["-y", "atlascloud-mcp"],
      "env": {
        "ATLASCLOUD_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

| Cliente | Dónde añadirlo |
|--------|-----------------|
| [Cursor](https://cursor.com) | Settings → MCP → Add Server |
| [Cline](https://github.com/cline/cline) | MCP Marketplace → Add Server |
| [Continue](https://continue.dev) | `config.yaml` → MCP |
| [Windsurf](https://codeium.com/windsurf) | Settings → MCP → Add Server |
| [VS Code (Copilot)](https://code.visualstudio.com) | `.vscode/mcp.json` o Settings → MCP |
| [Trae](https://trae.ai) | Settings → MCP → Add Server |
| [JetBrains IDEs](https://www.jetbrains.com) | Settings → Tools → AI Assistant → MCP |
| [ChatGPT Desktop](https://openai.com/chatgpt/desktop) | Settings → MCP |
| [Amazon Q Developer](https://aws.amazon.com/q/developer/) | MCP Configuration |
| [Roo Code](https://github.com/RooCodeInc/Roo-Code) | Settings → MCP → Add Server |

### ¿Prefieres Skills?

Si prefieres usar Skills en lugar de MCP, también ofrecemos un paquete [Atlas Cloud Skills](https://github.com/AtlasCloudAI/atlas-cloud-skills) para Claude Code y otros agentes compatibles con Skills.

## Herramientas disponibles

| Herramienta | Descripción |
|------|-------------|
| `atlas_search_docs` | Buscar en la documentación y los modelos de Atlas Cloud por palabra clave |
| `atlas_list_models` | Lista los modelos disponibles, filtrando por tipo (Text/Image/Video/Audio), subtipo (3d/tts/stt/music/lyrics) o palabra clave |
| `atlas_get_model_info` | Obtener información detallada del modelo, incluyendo esquema de la API, parámetros y ejemplos de uso |
| `atlas_generate_image` | Generar imágenes y modelos 3D (imagen-a-3D / texto-a-3D) con cualquier modelo de imagen compatible |
| `atlas_generate_video` | Generar vídeos con cualquier modelo de vídeo compatible |
| `atlas_generate_audio` | Generar audio — voz (TTS) y música/canciones (Suno, MiniMax Music) |
| `atlas_transcribe_audio` | Transcribir voz a texto (ASR) — reuniones, entrevistas, notas de voz |
| `atlas_quick_generate` | Generación de imagen/vídeo/audio en un paso — encuentra el modelo por palabra clave, construye los parámetros y envía |
| `atlas_upload_media` | Sube una imagen, audio, vídeo o documento local y obtén una URL para pasarla a cualquier modelo |
| `atlas_chat` | Chatea con modelos LLM — el endpoint y el formato de petición se eligen automáticamente según el modelo (OpenAI chat/responses, Anthropic messages, Gemini nativo); admite entrada de imagen/vídeo/audio |
| `atlas_get_prediction` | Consulta el estado y el resultado de una tarea de generación — URLs de medios, transcripciones, letras, portada y coste |
| `atlas_list_predictions` | Consulta tareas de generación anteriores — recupera un prediction ID perdido o revisa resultados previos |
| `atlas_get_balance` | Obtener el saldo de la cuenta y el resumen de créditos de tu API key |
| `atlas_get_model_usage` | Obtener el uso diario por modelo (solicitudes, tokens, recuentos de imagen/vídeo) en un rango de fechas |
| `atlas_get_model_costs` | Obtener los tramos de coste (gasto) diario por modelo en un rango de fechas |

## Ejemplos de uso

### Buscar modelos

> "Busca en Atlas Cloud modelos de generación de vídeo"

Tu asistente de IA usará `atlas_search_docs` o `atlas_list_models` para encontrar los modelos relevantes.

### Generar una imagen

> "Genera una imagen de un gato en el espacio usando Seedream"

El asistente hará lo siguiente:
1. Usar `atlas_list_models` para encontrar los modelos de imagen Seedream
2. Usar `atlas_get_model_info` para obtener los parámetros del modelo
3. Usar `atlas_generate_image` con los parámetros correctos

### Generar un vídeo

> "Crea un vídeo del lanzamiento de un cohete usando Kling v3"

El asistente hará lo siguiente:
1. Encontrar el modelo de vídeo Kling
2. Obtener su esquema para comprender los parámetros requeridos
3. Usar `atlas_generate_video` con los parámetros adecuados

### Subir una imagen local para editar o generar vídeo

> "Edita esta imagen /Users/me/photos/cat.jpg para añadir un sombrero"

El asistente hará lo siguiente:
1. Usar `atlas_upload_media` para subir el archivo local y obtener una URL
2. Encontrar un modelo de edición de imagen
3. Usar `atlas_generate_image` con la URL subida

> **Nota**: Los archivos subidos son solo para uso temporal con las tareas de generación de Atlas Cloud. Los archivos pueden eliminarse periódicamente. No lo utilices como alojamiento permanente de archivos — el abuso puede provocar la suspensión de la API key.

### Generar voz (TTS)

> "Lee esta frase en voz alta con Seed Audio: Welcome to Atlas Cloud"

El asistente hará lo siguiente:
1. Usar `atlas_list_models` con `type="Audio"` para encontrar el modelo TTS
2. Usar `atlas_generate_audio` con el texto que se va a sintetizar
3. Usar `atlas_get_prediction` para recuperar la URL del audio generado

### Generar un modelo 3D

> "Convierte esta foto de producto en un modelo 3D con Hunyuan 3D"

Los modelos 3D son modelos de tipo Image, por lo que el asistente usa `atlas_generate_image` con el parámetro `image` y recupera un archivo GLB/OBJ/USDZ mediante `atlas_get_prediction`.

### Chatear con un LLM

> "Pídele a Qwen que explique la computación cuántica"

El asistente usará `atlas_chat` con el modelo Qwen.

### Consultar saldo y uso

> "¿Cuánto crédito de Atlas Cloud me queda y cuánto he gastado este mes?"

El asistente usará `atlas_get_balance` para el saldo actual y `atlas_get_model_costs` para el desglose del gasto.

## Comentarios

¿Encontraste un error o quieres una función? [Abre un issue](https://github.com/AtlasCloudAI/mcp-server/issues). El servidor se distribuye como el paquete npm [`atlascloud-mcp`](https://www.npmjs.com/package/atlascloud-mcp) y como servidor alojado; este repositorio contiene la documentación y el seguimiento de issues.

## Más herramientas de Atlas Cloud

- 🧰 **¿Quieres usarlo desde la terminal?** → [atlascloud-cli](https://github.com/AtlasCloudAI/cli)
- 🤖 **¿Quieres usarlo en Claude Code / Cursor?** → [Atlas Cloud MCP Server](https://github.com/AtlasCloudAI/mcp-server)
- 🎬 **¿Lo quieres como Skill de Claude Code / Codex / Gemini CLI?** → [atlas-cloud-skills](https://github.com/AtlasCloudAI/atlas-cloud-skills)
- 🎨 **Nodos de ComfyUI** → [atlascloud_comfyui](https://github.com/AtlasCloudAI/atlascloud_comfyui)
- 🔁 **Nodos de n8n** → [n8n-nodes-atlascloud](https://github.com/AtlasCloudAI/n8n-nodes-atlascloud)
- 💬 **Únete a nuestro Discord** → [discord.gg/MWmMr4q9es](https://discord.gg/MWmMr4q9es)
- 🌐 **Sitio web** → [atlascloud.ai](https://www.atlascloud.ai?utm_source=github&utm_campaign=mcp-server)

## Licencia

MIT
