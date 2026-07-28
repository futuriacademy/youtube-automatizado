# 5. Conseguir la clave del generador de vídeo (Runway o Pika Labs)

Puedes usar cualquiera de las dos. Aquí tienes ambas opciones — elige una.

⚠️ Estas herramientas cambian sus precios y su web con frecuencia. Si algo no coincide exactamente con lo de aquí, revisa la documentación oficial actualizada (los enlaces están abajo).

## Opción A — Runway (la que trae el flujo por defecto)

1. Ve a [dev.runwayml.com](https://dev.runwayml.com) y crea una cuenta de desarrollador.
2. Crea una organización cuando te lo pida.
3. Ve a la pestaña **API Keys**, crea una nueva y cópiala (solo se muestra una vez).
4. Ve a **Billing** y añade crédito — el mínimo para empezar suele ser 10$.
5. En n8n, abre el nodo **"4. Generar el video (Runway o Pika)"** y sustituye `PEGA_AQUI_TU_API_KEY_DE_RUNWAY` por tu clave.
6. Revisa en la [documentación oficial de la API de Runway](https://docs.dev.runwayml.com/guides/setup/) que la URL y el nombre del modelo (`gen4_turbo`) siguen siendo los correctos — a veces cambian de nombre.

## Opción B — Pika Labs (vía fal.ai)

1. Ve a [pika.art/api](https://pika.art/api) o a [fal.ai](https://fal.ai) (Pika ahora funciona a través de su plataforma).
2. Crea una cuenta y genera tu API key.
3. El coste ronda 0,05$ por segundo de vídeo generado.
4. En n8n, cambia en el nodo "4. Generar el video (Runway o Pika)":
   - La URL por el endpoint de Pika/fal.ai que te den en su documentación
   - El header `Authorization` por el que pida su API (puede ser `Authorization: Key TU_CLAVE` en vez de `Bearer`)
   - El cuerpo (Body) por el formato que pida su documentación (el texto del guion sigue viniendo del paso anterior)

## Un aviso importante sobre este paso

Generar vídeo con IA a partir de texto/voz es la parte más "viva" de todo el flujo — las herramientas cambian mucho. Si el nodo te da error, casi siempre es porque cambiaron algo en su API: entra en su documentación oficial, mira el ejemplo de petición (request) que dan, y ajusta la URL/headers/cuerpo del nodo para que coincida.

Siguiente paso: [`06-conectar-youtube.md`](06-conectar-youtube.md)
