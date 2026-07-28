# 6. Conectar tu canal de YouTube

Este paso usa el nodo nativo de YouTube de n8n, que se conecta a tu cuenta de Google con un par de clics (no necesitas copiar ninguna clave a mano).

## Crear las credenciales en Google Cloud (una sola vez)

1. Ve a [console.cloud.google.com](https://console.cloud.google.com) y crea un proyecto nuevo (o usa uno existente).
2. En el buscador de arriba, escribe "YouTube Data API v3" y actívala para tu proyecto (botón "Habilitar").
3. Ve a **APIs y servicios → Pantalla de consentimiento OAuth**. Elige "Externo", rellena el nombre de la app (ej. "Mis Shorts IA") y tu email. Guarda.
4. Ve a **APIs y servicios → Credenciales → Crear credenciales → ID de cliente de OAuth**.
5. Tipo de aplicación: **Aplicación web**.
6. En "URI de redirección autorizados", pega la URL que te da n8n (aparece en el siguiente paso, dentro de n8n, cuando crees la credencial de YouTube).
7. Guarda y copia el **Client ID** y el **Client Secret** que te da Google.

## Conectarlo en n8n

1. Abre el nodo **"5. Subir a YouTube"** en tu flujo.
2. En "Credential for YouTube OAuth2 API", haz clic en "Create New".
3. Pega el Client ID y Client Secret de Google.
4. n8n te dará una URL de redirección — cópiala y pégala en el paso 6 de arriba (en Google Cloud), si no lo has hecho ya.
5. Haz clic en "Sign in with Google" dentro de n8n y autoriza el acceso a tu canal de YouTube.
6. Guarda la credencial.

## Nota de seguridad

El flujo sube los vídeos como **"privado"** por defecto (lo verás en el nodo, campo `privacyStatus: private`). Así puedes revisar el resultado antes de hacerlo público. Cuando confíes en el flujo, cambia ese campo a `public` o `unlisted`.

Siguiente paso: [`07-probar-y-automatizar.md`](07-probar-y-automatizar.md)
