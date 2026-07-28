# 7. Importar, probar y automatizar

## Importar el flujo

1. Abre tu n8n.
2. En la pantalla de Workflows, haz clic en el botón de opciones (los 3 puntos) → **Import from File**.
3. Selecciona el archivo `workflow-shorts-automaticos.json` de este repo.
4. Verás los 6 nodos ya conectados en orden.

## Probarlo por primera vez

1. Cambia el texto del nodo **"1. Define el tema del video AQUI"** por el tema que quieras para tu primer short.
2. Comprueba que en cada nodo (2, 3, 4 y 5) has pegado ya tus claves reales (pasos 3-6 de esta guía).
3. Haz clic en el nodo **"0. Pulsa aquí para probar"** y luego en el botón **"Execute workflow"** (o el botón de reproducir de n8n).
4. Ve mirando cada nodo según se ejecuta (se ponen en verde si funcionan, rojo si hay error). Si un nodo falla, haz clic en él y lee el mensaje de error — casi siempre es una clave mal pegada o un límite de crédito agotado.
5. Si todo sale bien, revisa el vídeo que ha subido a tu canal de YouTube (en modo privado).

## Dejarlo automático

Cuando el flujo ya te funcione bien en manual:

1. Añade un nodo **Schedule Trigger** (Disparador programado) antes del nodo "1. Define el tema del video AQUI".
2. Configúralo con la frecuencia que quieras (ej. "cada día a las 9:00").
3. Conecta este nuevo nodo al nodo "1. Define el tema del video AQUI" (puedes dejar también el disparador manual para poder probarlo cuando quieras).
4. Activa el flujo con el interruptor de arriba a la derecha ("Active").

## Sobre el tema de cada vídeo

Con el flujo tal cual, el tema es siempre el mismo texto fijo del nodo 1. Si quieres que cambie cada vez (para no repetir tema), puedes:
- Cambiarlo tú a mano antes de cada ejecución, o
- Conectar el nodo 1 a una lista de temas en una Google Sheet, para que vaya rotando solo (esto ya es un paso más avanzado — pregunta en los comentarios si quieres que se añada una guía de esto).

¡Listo! Ya tienes tu canal generando shorts solo.
