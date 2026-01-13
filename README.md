# Smole-agent1
# Smole Agent — Ejemplo básico

> Agente de ejemplo que busca novedades sobre inteligencia artificial, genera un resumen y guarda el resultado en `reporte_ai.txt`.

## Contenido
- `firstagent.py`: script principal.

## Requisitos
- Windows, Python 3.10+ (el entorno usa 3.12).
- Entorno virtual opcional pero recomendado.

## Instalación rápida

1. Crear/activar el entorno virtual:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

2. Instalar dependencias necesarias:

```powershell
pip install smolagents ddgs
```

Si usas otros proveedores de modelos, instala sus SDKs (por ejemplo `openai`) según necesites.

## Configurar acceso al modelo (HuggingFace Inference)

El ejemplo puede usar HuggingFace Inference. Puedes pasar el token directamente en el código o (recomendado) como variable de entorno:

```powershell
setx HF_TOKEN "tu_token_aqui"
# o en PowerShell actual (temporal para la sesión):
$env:HF_TOKEN = "tu_token_aqui"
```

En `firstagent.py` el `InferenceClientModel` también acepta el parámetro `token` si prefieres embebérlo (no recomendado para repos públicos).

## Ejecutar

Desde la carpeta `first-agent` con el entorno activado:

```powershell
python firstagent.py

# Mostrar el archivo resultante
type reporte_ai.txt
```

## ¿Dónde se guardan los resultados?

El script escribe la salida completa del agente en `reporte_ai.txt` en el mismo directorio de `firstagent.py`.
Si quieres extraer solo el texto del resumen, modifica la sección que guarda el archivo para filtrar `result`.

## Servidores MCP (opcional)

El código original puede usar servidores MCP (`browser`, `fs`). Si los necesitas, arranca los servicios y actualiza las URLs en `firstagent.py`.

## Solución de problemas
- `ModuleNotFoundError: No module named 'smolagents'` → activa el venv y `pip install smolagents`.
- `ImportError: You must install package 'ddgs'` → `pip install ddgs`.
- `NotImplementedError: This method must be implemented in child classes` → significa que estás usando `Model` base; usa `InferenceClientModel`, `OpenAIModel`, `LiteLLMModel`, etc.

## Extensiones sugeridas
- Añadir herramientas de búsqueda adicionales (`DuckDuckGoSearchTool`, `GoogleSearchTool`).
- Usar `LocalPythonExecutor` o un MCP `fs` para que el agente escriba archivos directamente en un servidor remoto.

---

Si quieres, hago un commit del `README.md` y preparo un `requirements.txt` con las dependencias actuales.
