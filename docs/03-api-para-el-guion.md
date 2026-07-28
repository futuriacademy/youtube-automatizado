# 3. Conseguir la clave (API key) de la IA que escribe el guion

El flujo viene configurado con OpenAI (ChatGPT) por defecto porque es la más sencilla de activar. Si prefieres usar Claude, al final de esta guía tienes cómo cambiarlo.

## Conseguir tu API key de OpenAI

1. Ve a [platform.openai.com](https://platform.openai.com) y crea una cuenta (o entra con la que ya tengas de ChatGPT).
2. Añade un método de pago en Billing — la IA para escribir un guion corto cuesta céntimos, no hace falta cargar mucho (con 5$ tienes para muchísimos guiones).
3. Ve a la sección **API keys** (menú de la izquierda).
4. Haz clic en "Create new secret key", ponle un nombre (ej. "shorts-n8n") y cópiala. **Solo se muestra una vez**, guárdala en un sitio seguro.

## Ponerla en el flujo de n8n

1. Abre el flujo importado en n8n.
2. Haz doble clic en el nodo **"2. Escribir el guion (IA)"**.
3. En la lista de "Header Parameters", busca el campo `Authorization`.
4. Donde pone `Bearer PEGA_AQUI_TU_API_KEY_DE_OPENAI`, sustituye solo la parte `PEGA_AQUI_TU_API_KEY_DE_OPENAI` por tu clave real. Debe quedar así: `Bearer sk-proj-xxxxxxxx...` (no borres la palabra "Bearer" ni el espacio).
5. Guarda el nodo.

## Si prefieres usar Claude (Anthropic) en vez de OpenAI

1. Consigue tu API key en [console.anthropic.com](https://console.anthropic.com) (sección API Keys).
2. En el nodo "2. Escribir el guion (IA)", cambia:
   - La URL a `https://api.anthropic.com/v1/messages`
   - El header `Authorization` por uno nuevo llamado `x-api-key` con tu clave de Claude
   - Añade otro header `anthropic-version` con el valor `2023-06-01`
   - El cuerpo (Body) cambia de formato: consulta la [documentación oficial de la API de Claude](https://docs.claude.com/en/api/messages) para el JSON exacto, que puede variar.

Siguiente paso: [`04-api-elevenlabs.md`](04-api-elevenlabs.md)
