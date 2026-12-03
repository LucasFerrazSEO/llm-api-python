[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# llm-api-python

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg) [![tests](https://github.com/LucasFerrazSEO/llm-api-python/actions/workflows/tests.yml/badge.svg)](https://github.com/LucasFerrazSEO/llm-api-python/actions/workflows/tests.yml)

`llm-api-python` es un conjunto de scripts de Python listos para usar que
envían un prompt a un modelo de IA a través de su API y reciben la
respuesta: ChatGPT (OpenAI), Claude, Gemini, Grok, Perplexity, DeepSeek,
Mistral, Groq, OpenRouter, Qwen, Kimi, Maritaca (Sabiá) y Ollama. Cada
script es un único archivo que usa solo la biblioteca estándar de Python,
así que puedes copiar un archivo, configurar la clave de API y ejecutarlo,
sin instalar nada.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Scripts de Python de un solo archivo que envían un prompt a las API de 13 modelos de IA y devuelven la respuesta |
| Para quién es | Desarrolladores y quien quiera llamar a API de IA desde Python sin instalar paquetes |
| Problema que resuelve | Llamar a cada proveedor de IA desde Python con un archivo autocontenido por proveedor, que se copia, recibe la clave y se ejecuta |
| Qué incluye | ChatGPT, Claude, Gemini, Grok, Perplexity, DeepSeek, Mistral, Groq, OpenRouter, Qwen, Kimi, Maritaca y Ollama, streaming y modo conversación, versiones con SDK oficial, pruebas sin conexión |
| Entrada | Prompt como argumento, por la entrada estándar o en modo conversación, prompt de sistema opcional |
| Salida | Texto de la respuesta en la terminal, JSON sin procesar con --json, fuentes web numeradas cuando el proveedor las devuelve |
| Requisitos | Python 3.9+, solo biblioteca estándar en los scripts de la raíz (sdk/ usa los paquetes oficiales), una clave de API del proveedor (Ollama no la necesita) |
| Dónde se ejecuta | En tu equipo, enviando el prompt a la API del proveedor (uso facturado por el proveedor), Ollama ejecuta los modelos localmente |
| Superficies relacionadas | ChatGPT, Claude, Gemini y Perplexity a través de sus API, que difieren de las aplicaciones |
| Limitaciones | Solo texto (sin imágenes, audio, carga de archivos ni llamadas a herramientas), y los ids de modelo predeterminados se comprobaron el 2026-09-28 y van a quedar desactualizados |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Proveedores](#proveedores)
- [Requisitos](#requisitos)
- [Inicio rápido](#inicio-rápido)
- [Línea de comandos](#línea-de-comandos)
- [Úsalo en tu propio código](#úsalo-en-tu-propio-código)
- [Versiones con los SDK oficiales](#versiones-con-los-sdk-oficiales)
- [Enviar un prompt a varias IA](#enviar-un-prompt-a-varias-ia)
- [Errores](#errores)
- [Pruebas](#pruebas)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Proveedores

| Archivo | Proveedor | Variable de la clave | Modelo predeterminado | Formato de la API |
|---|---|---|---|---|
| [`chatgpt.py`](chatgpt.py) | OpenAI | `OPENAI_API_KEY` | `gpt-6-luna` | Chat Completions |
| [`claude.py`](claude.py) | Anthropic Claude | `ANTHROPIC_API_KEY` | `claude-haiku-4-5` | Messages API (formato propio) |
| [`gemini.py`](gemini.py) | Google Gemini | `GEMINI_API_KEY` o `GOOGLE_API_KEY` | `gemini-3.5-flash-lite` | generateContent (formato propio) |
| [`grok.py`](grok.py) | xAI Grok | `XAI_API_KEY` | `grok-4.3` | Compatible con OpenAI |
| [`perplexity.py`](perplexity.py) | Perplexity | `PERPLEXITY_API_KEY` | preset `fast` | Agent API (formato propio) |
| [`deepseek.py`](deepseek.py) | DeepSeek | `DEEPSEEK_API_KEY` | `deepseek-flash` | Compatible con OpenAI |
| [`mistral.py`](mistral.py) | Mistral AI | `MISTRAL_API_KEY` | `mistral-small-latest` | Compatible con OpenAI |
| [`groq.py`](groq.py) | Groq (inferencia rápida de modelos abiertos) | `GROQ_API_KEY` | `llama-3.1-8b-instant` | Compatible con OpenAI |
| [`openrouter.py`](openrouter.py) | OpenRouter (muchos modelos, una sola clave) | `OPENROUTER_API_KEY` | `openrouter/auto` | Compatible con OpenAI |
| [`qwen.py`](qwen.py) | Alibaba Qwen (Model Studio) | `DASHSCOPE_API_KEY` | `qwen-flash` | Compatible con OpenAI |
| [`kimi.py`](kimi.py) | Moonshot AI Kimi | `MOONSHOT_API_KEY` | `kimi-k2.6` | Compatible con OpenAI |
| [`maritaca.py`](maritaca.py) | Maritaca AI (Sabiá, enfocado en portugués) | `MARITACA_API_KEY` | `sabiazinho-4` | Compatible con OpenAI |
| [`ollama.py`](ollama.py) | Ollama (modelos en tu propio equipo) | ninguna | `llama3.2` | Compatible con OpenAI |

Los modelos predeterminados se comprobaron en la documentación de cada
proveedor el 2026-09-28. Los ids de modelo cambian con frecuencia; para usar
otro, pasa `--model` o define la variable del modelo (por ejemplo
`OPENAI_MODEL`) en `.env`.

Diez de los trece archivos comparten el mismo código y solo se diferencian
en un breve bloque "Provider settings" al inicio, porque esas APIs copian el
formato Chat Completions de OpenAI. Claude, Gemini y Perplexity tienen
formatos propios, y sus archivos convierten por ti los mensajes habituales
`{"role", "content"}`.

## Requisitos

Python 3.9 o superior. Los scripts de la raíz del repositorio usan solo la
biblioteca estándar. La carpeta opcional [`sdk/`](sdk/) usa los paquetes
oficiales listados en `sdk/requirements.txt`.

Necesitas una clave de API del proveedor que quieras usar (los enlaces están
en [`.env.example`](.env.example)). El uso de la API lo factura el
proveedor, aparte de cualquier suscripción al chat de ChatGPT, Claude o
Gemini. Ollama se ejecuta localmente y no necesita clave.

## Inicio rápido

```bash
git clone https://github.com/LucasFerrazSEO/llm-api-python.git
cd llm-api-python
cp .env.example .env        # on Windows: copy .env.example .env
```

Abre `.env`, pega tu clave en la línea correspondiente (por ejemplo
`OPENAI_API_KEY=sk-...`) y ejecuta:

```bash
python chatgpt.py "Explain recursion in one sentence"
```

Los scripts leen la clave del entorno o de un archivo `.env` en la carpeta
actual o en la carpeta del script. Una variable ya definida en el entorno
siempre prevalece sobre el archivo.

## Línea de comandos

Todos los scripts de la raíz aceptan las mismas opciones:

```bash
python claude.py "Your prompt"                        # send and print the reply
python claude.py --stream "Your prompt"               # print the reply while it is generated
python claude.py --chat                               # conversation with history (/reset, /exit)
python claude.py --system "Answer in Portuguese" "Hi" # system prompt
python claude.py --model claude-sonnet-5 "Hi"         # another model
python claude.py --max-tokens 300 --temperature 0.2 "Hi"
python claude.py --json "Hi"                          # print the raw JSON response
cat notes.txt | python claude.py -                    # read the prompt from stdin
```

Opciones adicionales: `gemini.py --search` fundamenta la respuesta con la
Búsqueda de Google, y `perplexity.py --preset fast|low|medium|high|xhigh`
elige la profundidad de la investigación web. Cuando el proveedor devuelve
fuentes web (Perplexity, Gemini con `--search`), se imprimen como una lista
numerada después de la respuesta.

## Úsalo en tu propio código

Cada archivo es también un módulo con tres funciones:

```python
from chatgpt import ask, send, complete

# one prompt, reply as text
print(ask("Write a slogan for a bakery"))

# a conversation, with a system prompt
history = [
    {"role": "user", "content": "My name is Ana."},
    {"role": "assistant", "content": "Nice to meet you, Ana."},
    {"role": "user", "content": "What is my name?"},
]
print(send(history, system="Answer briefly"))

# streaming, plus the sources and the raw response
text, sources, raw = complete(history, stream=True, on_token=lambda t: print(t, end=""))
```

Las mismas llamadas funcionan con `claude`, `gemini`, `grok` y los demás
archivos, así que cambiar de proveedor significa cambiar el import. Los
fallos lanzan `APIError` con un mensaje legible.

## Versiones con los SDK oficiales

Si prefieres las bibliotecas oficiales, la carpeta [`sdk/`](sdk/) tiene el
mismo envío y recepción con ellas:

```bash
pip install -r sdk/requirements.txt
python sdk/chatgpt_sdk.py "Hi"                     # OpenAI SDK, Responses API
python sdk/claude_sdk.py --stream "Hi"             # Anthropic SDK
python sdk/gemini_sdk.py --search "Hi"             # Google Gen AI SDK
python sdk/openai_compatible_sdk.py deepseek "Hi"  # OpenAI SDK pointed at another provider
```

`openai_compatible_sdk.py` muestra que el SDK de OpenAI funciona con Grok,
DeepSeek, Mistral, Groq, OpenRouter, Qwen, Kimi, Maritaca y Ollama cambiando
solo `base_url`, la clave y el modelo.

## Enviar un prompt a varias IA

[`examples/ask_many.py`](examples/ask_many.py) envía el mismo prompt a cada
proveedor con clave en `.env` e imprime cada respuesta con su tiempo de
respuesta:

```bash
python examples/ask_many.py "Explain recursion in one sentence"
python examples/ask_many.py --only claude,gemini,grok "Hello"
```

## Errores

Los scripts convierten los errores HTTP en mensajes breves: clave inválida o
ausente (401, y el 400 que Gemini y Grok devuelven ante una clave
incorrecta), sin créditos (402, o el `insufficient_quota` de OpenAI), sin
permiso (403), modelo o URL incorrectos (404) y límite de solicitudes (429).
Los límites de solicitudes, los errores del servidor y el 529 de Anthropic
(sobrecargado) se reintentan hasta tres veces, respetando `Retry-After`. La
falta de créditos no se reintenta. El mensaje propio del proveedor siempre
se muestra debajo del resumen.

Cada archivo acepta también una variable para sustituir la URL
(`OPENAI_API_URL`, `ANTHROPIC_API_URL`, `GEMINI_API_URL`, etc.), útil para
un proxy, una pasarela, otra región (Qwen) o la nube de Ollama.

## Pruebas

```bash
python -m unittest discover -s tests -v
```

Las pruebas inician un servidor falso local que responde en los formatos de
OpenAI, Claude, Gemini y Perplexity, así que no necesitan clave ni gastan
créditos. Cubren el formato de la solicitud de cada archivo, el streaming,
las fuentes, el prompt de sistema, los reintentos, los mensajes de error, el
cargador de `.env` y el historial del chat. GitHub Actions las ejecuta en
Python 3.9 y 3.13.

## Preguntas frecuentes

**¿La API es lo mismo que la app de ChatGPT, Claude o Gemini?**
No. La API te da el modelo; las apps añaden encima sus propias funciones,
memoria y configuración. La búsqueda web, por ejemplo, está activada por
defecto en Perplexity, es opcional en Gemini (`--search`) y está desactivada
en los demás scripts de aquí, así que las respuestas sobre hechos recientes
pueden diferir de lo que muestra la app.

**¿Necesito instalar algo?**
No para los scripts de la raíz del repositorio: basta con Python 3.9 o
superior. Solo la carpeta `sdk/` necesita `pip install`.

**¿Puedo copiar solo un archivo a mi proyecto?**
Sí. Cada archivo de la raíz es autocontenido: `claude.py` no depende de
ningún otro archivo de este repositorio. El único archivo compartido es
`.env`, y puedes definir las variables en el entorno en su lugar.

**¿Qué proveedor es gratuito?**
Ollama ejecuta modelos en tu equipo sin costo. Algunos proveedores ofrecen
planes gratuitos o créditos de prueba, y esas ofertas cambian; consulta la
página de precios de cada proveedor.

**¿Cuál es la diferencia entre Grok y Groq?**
Grok es el modelo de xAI (`grok.py`). Groq es una empresa que sirve modelos
abiertos como Llama muy rápido (`groq.py`).

## Limitaciones

Los ids de modelo y los endpoints predeterminados se comprobaron el
2026-09-28 y van a quedar desactualizados; la variable del modelo en `.env`
permite actualizarlos sin editar el código. Los scripts solo envían y
reciben texto: imágenes, audio, carga de archivos y llamadas a herramientas
quedan fuera del alcance. `perplexity.py` usa la Agent API porque Perplexity
dejó de dar soporte al endpoint Sonar Chat Completions el 2026-09-27. Los
archivos `groq.py`, `mistral.py` y `ollama.py` tienen el mismo nombre que los
paquetes pip de esas empresas, así que si instalas el paquete oficial en la
misma carpeta, cambia el nombre del archivo antes de importarlo. Las pruebas
sin conexión comprueban el manejo de la solicitud y la respuesta contra un
servidor falso que sigue cada formato documentado; no sustituyen una llamada
real con tu propia clave.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é LLM?](https://lucasferrazseo.com/glossario/llm/) (entrada del glosario de Lucas Ferraz SEO): qué es el modelo de lenguaje detrás de ChatGPT, Gemini y Claude, cómo se entrena y sus riesgos.
- [O que é prompt de sistema (system prompt)?](https://lucasferrazseo.com/glossario/prompt-de-sistema/) (entrada del glosario de Lucas Ferraz SEO): qué es el prompt de sistema y en qué se diferencia del prompt del usuario, como en la opción --system.
- [Quanto as IAs discordam entre si em três estudos meus](https://lucasferraz.com/blog/quanto-as-ias-discordam-entre-si/) (artículo en lucasferraz.com): tres estudios de 2026 que muestran a cada IA citando fuentes y empresas distintas para la misma pregunta.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol): Protocolo abierto y reproducible para medir la citación y la recomendación de marca en las superficies de búsqueda con IA.
- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger): CLI que registra rondas de citación en IA y calcula el share of voice por marca.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que convierte una URL en el markdown limpio que un crawler de IA lee sin JavaScript.
- [ai-prose-patterns-pt](https://github.com/LucasFerrazSEO/ai-prose-patterns-pt): CLI que señala seis construcciones estructurales comunes en textos en portugués generados por máquina.
- [awesome-generative-engine-optimization](https://github.com/LucasFerrazSEO/awesome-generative-engine-optimization): Lista curada y verificada de fuentes primarias sobre Generative Engine Optimization.

## Cómo contribuir

Los reportes de errores y los nuevos proveedores son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/llm-api-python/issues).
Un nuevo proveedor compatible con OpenAI solo necesita una copia de
`chatgpt.py` con un nuevo bloque "Provider settings" y una línea en las
pruebas.

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
