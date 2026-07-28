# 🤖 Shorts de YouTube automáticos con n8n + IA

Este repo te da todo lo necesario para montar el flujo que ves en el vídeo: un robot que **escribe el guion, genera la voz, genera el vídeo y lo sube a YouTube solo**, sin que tengas que grabar ni editar nada.

No hace falta saber programar. Si sabes copiar y pegar una clave (API key) en una casilla, puedes montarlo.

## ⚠️ Antes de nada: esto no es 100% gratis

El vídeo dice "gratis" porque **la automatización en sí (n8n) es gratis**. Pero el flujo usa 3 servicios de pago por uso (muy baratos, pero de pago):

| Servicio | Para qué | Coste aproximado |
|---|---|---|
| **n8n** | El "robot" que conecta todo | Gratis si te lo autoalojas · o prueba de 14 días gratis en la nube |
| **API de IA para el guion** (OpenAI, Claude...) | Escribe el texto del short | Céntimos por guion |
| **ElevenLabs** | Convierte el texto en voz | Necesitas el plan de pago más bajo para tener acceso a la API (el plan gratis NO da acceso a la API) |
| **Runway o Pika Labs** | Convierte la voz/guion en vídeo | Se paga por segundo generado (unos 0,05$/segundo en Pika) |
| **YouTube Data API** | Sube el vídeo automáticamente | Gratis (con límite diario de subidas, de sobra para 1 short/día) |

Con esto puedes hacer varios shorts al mes por poco dinero — no es gratis del todo, pero sí muy barato comparado con pagar a un editor.

## 🚀 Quick start (menos de 5 minutos para entender el flujo)

1. Crea tu cuenta de n8n → [`docs/02-crear-cuenta-n8n.md`](docs/02-crear-cuenta-n8n.md)
2. Importa el archivo [`workflow-shorts-automaticos.json`](workflow-shorts-automaticos.json) de este repo en tu n8n (Workflows → Import from File)
3. Ve rellenando cada API key siguiendo las guías de la carpeta [`docs/`](docs/), en este orden:
   - [`03-api-para-el-guion.md`](docs/03-api-para-el-guion.md) — la IA que escribe el texto
   - [`04-api-elevenlabs.md`](docs/04-api-elevenlabs.md) — la voz
   - [`05-api-generador-de-video.md`](docs/05-api-generador-de-video.md) — el vídeo
   - [`06-conectar-youtube.md`](docs/06-conectar-youtube.md) — la subida automática
4. Pruébalo y déjalo programado → [`07-probar-y-automatizar.md`](docs/07-probar-y-automatizar.md)

## 📁 Qué hay en este repo

```
workflow-shorts-automaticos.json   ← el flujo listo para importar en n8n
docs/
  01-que-necesitas-y-cuanto-cuesta.md
  02-crear-cuenta-n8n.md
  03-api-para-el-guion.md
  04-api-elevenlabs.md
  05-api-generador-de-video.md
  06-conectar-youtube.md
  07-probar-y-automatizar.md
LICENSE
```

## 🧠 Cómo funciona el flujo (en palabras normales)

```
1. Defines el tema de tu vídeo (una frase)
        ↓
2. Un nodo de IA escribe el guion corto sobre ese tema
        ↓
3. ElevenLabs convierte el guion en una voz narrando
        ↓
4. Runway o Pika Labs convierten eso en un vídeo
        ↓
5. n8n sube el vídeo a tu canal de YouTube automáticamente
```

Puedes dejarlo en manual (le das a "Ejecutar" cuando quieras) o programado para que se repita solo cada día/semana — eso se explica en el último paso.

## ❓ Dudas

Si algo no encaja o un servicio ha cambiado su web (esto pasa a menudo con herramientas de IA), comenta en el vídeo o el repo y se actualiza la guía.

## Licencia

MIT — úsalo, cámbialo, compártelo libremente.
