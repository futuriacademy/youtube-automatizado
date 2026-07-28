# 4. Conseguir la clave de ElevenLabs (la voz)

⚠️ Importante: el plan **gratis** de ElevenLabs **no da acceso a la API** (solo sirve para probar la voz en su web). Necesitas al menos su plan de pago más bajo (el "Starter").

## Pasos

1. Ve a [elevenlabs.io](https://elevenlabs.io) y crea una cuenta.
2. Contrata el plan Starter (o superior) en la sección de precios/suscripción.
3. Ve a tu perfil (icono arriba a la derecha) → **API Keys** (o "Profile + API Key").
4. Copia tu API key.

## Elegir una voz (Voice ID)

1. En el menú de ElevenLabs, entra en **Voices**.
2. Elige una voz en español que te guste (hay varias en la biblioteca, o puedes clonar la tuya si tu plan lo permite).
3. Haz clic en la voz elegida y copia su **Voice ID** (normalmente aparece al pulsar "Use" o en los ajustes de la voz — es un código largo de letras y números).

## Ponerlo en el flujo de n8n

1. Abre el nodo **"3. Generar la voz (ElevenLabs)"**.
2. En la URL, sustituye `PEGA_AQUI_EL_VOICE_ID` por el Voice ID que copiaste.
3. En "Header Parameters", en el campo `xi-api-key`, sustituye `PEGA_AQUI_TU_API_KEY_DE_ELEVENLABS` por tu clave real.
4. Guarda el nodo.

Siguiente paso: [`05-api-generador-de-video.md`](05-api-generador-de-video.md)
