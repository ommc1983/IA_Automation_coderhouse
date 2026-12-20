# Asistente de ventas para panadería

Chatbot de terminal en Python para probar un asistente de pedidos de pastelería. Usa OpenAI para generar las respuestas y recupera información desde archivos locales de catálogo, stock, precios, transferencia de prueba y cambios/devoluciones.

> **Importante:** el catálogo, el stock y los precios incluidos son datos de demostración. La cuenta bancaria es completamente ficticia: no realices transferencias. La guía de cambios también es ficticia y no reemplaza una política comercial ni la normativa vigente.

## Ejemplo: uso de un LLM con OpenAI

El asistente envía el prompt del sistema, el mensaje del usuario y el contexto recuperado de los archivos locales a un modelo de lenguaje (LLM) de OpenAI. La imagen muestra la plataforma de OpenAI, donde se pueden consultar modelos y el uso de la API.

![Panel de OpenAI con modelos disponibles y estadísticas de uso de la API](openai.png)

## Requisitos

- macOS con Python 3 instalado.
- Una clave de API de OpenAI.
- Terminal zsh o terminal integrada de VS Code.

## Instalación y ejecución

Abre una terminal y entra a esta carpeta:

### 1. Crear el entorno virtual

```bash
python3 -m venv .venv
```

### 2. Activar el entorno virtual

```bash
source .venv/bin/activate
```

Cuando esté activo, normalmente verás `(.venv)` al inicio de la línea de la terminal.

### 3. Instalar los paquetes de requirements.txt

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

El archivo instala `openai` para conectarse a la API y `python-dotenv` para leer la configuración del archivo `.env`.

### 4. Configurar la clave de OpenAI

Crea o edita `.env` en esta carpeta y añade:

```dotenv
OPENAI_API_KEY=tu_clave_de_openai
```

Opcionalmente, puedes seleccionar otro modelo:

```dotenv
OPENAI_MODEL=gpt-4.1-mini
```

Reemplaza el valor de ejemplo por tu clave real en tu propio equipo. **No publiques ni compartas `.env`, ni agregues la clave al código o a Git.**

### 5. Ejecutar el asistente

Con el entorno virtual activo:

```bash
python asistente_ventas.py
```

También se puede ejecutar sin activar primero el entorno:

```bash
.venv/bin/python asistente_ventas.py
```

## Comandos del chat

- Escribe una consulta para hablar con el asistente.
- `/reiniciar` borra el historial de la conversación actual.
- `/salir` termina el chat y guarda la conversación como Markdown en `pruebas/`.
- `Ctrl+C` interrumpe el proceso; para generar el reporte Markdown, usa `/salir`.

Cada transcripción tiene nombre único, por ejemplo `pruebas/conversacion_20261219_193853_115505.md`.

## Componentes del proyecto

| Archivo o componente | Función |
| --- | --- |
| `asistente_ventas.py` | Punto de entrada. Carga la configuración, solicita contexto RAG, envía el historial y las instrucciones a OpenAI, administra `/reiniciar` y `/salir`, y exporta la conversación a Markdown. |
| `SYSTEM_PROMPT` | Define el rol, el alcance, el flujo de pedidos, los límites del asistente y la regla de no inventar información. |
| `normalize_text()` y `search_terms()` | Normalizan tildes y mayúsculas y preparan términos para la recuperación local. |
| `select_products()` | Busca productos por coincidencia de nombre, alias o categoría. Es una búsqueda local por términos, no una búsqueda vectorial. |
| `is_return_policy_query()` y `format_return_policy()` | Detectan consultas de cambios, devoluciones o reclamos y convierten la guía a contexto legible. |
| `retrieve_context()` | Lee los archivos de datos y prepara solo el contexto relevante que se incluye en la consulta a OpenAI. Para stock y precio exige una fila con la fecha de hoy. |
| `save_conversation_markdown()` | Crea el reporte de la conversación al elegir `/salir`. |
| `catalogo_pasteleria.json` | Catálogo de demostración con hasta 10 productos, descripciones, categorías y alias. |
| `stock_precios_diarios.csv` | Datos de demostración diarios. Sus columnas son fecha (`AAAA-MM-DD`), identificador, stock, precio en CLP y unidad. Actualiza la fecha, cantidades y precios para cada día antes de usarlo. |
| `datos_transferencia_prueba.json` | Datos bancarios inventados únicamente para probar el flujo; no sirven para pagos reales. |
| `politica_cambios_devoluciones.json` | Guía ficticia de atención de cambios, devoluciones y reclamos, recuperada para esas consultas. |
| `.env` | Configuración local de la clave y, opcionalmente, del modelo de OpenAI. Debe mantenerse privada. |
| `requirements.txt` | Lista de dependencias Python que se instalan con `pip install -r requirements.txt`. |
| `pruebas/` | Carpeta donde se crean las transcripciones Markdown después de usar `/salir`. |

## Cómo funciona el RAG

1. El usuario envía una consulta.
2. El programa normaliza el texto y busca términos en el catálogo, o detecta si pregunta por la guía de cambios/devoluciones.
3. Para productos encontrados, combina la descripción del catálogo con el stock y precio que tengan fecha igual a la del sistema.
4. Incluye los datos ficticios de transferencia y, cuando corresponde, la guía de cambios/devoluciones en el contexto que recibe OpenAI.
5. El modelo responde siguiendo el prompt y el contexto recuperado. Si no encuentra respaldo suficiente, debe pedir información o derivar; no debe inventar disponibilidad o precio.

## Actualización diaria de stock y precios

Edita `stock_precios_diarios.csv` y agrega o actualiza una fila por producto con la fecha actual en formato `AAAA-MM-DD`. El identificador de `producto_id` debe coincidir con el `id` de `catalogo_pasteleria.json`. Si la fecha no corresponde al día actual, el programa no la considera confirmación vigente.
