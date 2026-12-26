# Crear la aplicación de FB 

https://developers.facebook.com/apps

Meta App: Selecciona la aplicación que has creado.

Dar los siguientes permisos a la aplicación:
✅ instagram_basic: acceder a los datos de tu Instagram.
✅ pages_read_engagement: acceder a información de tu página de Facebook.
✅ pages_show_list: identificar las páginas de Facebook que administras.

Autoriza el acceso desde Facebook.

# Generar un token

## Ir a Graph API Explorer

👉 https://developers.facebook.com/tools/explorer


Copia el token generado.

Meta documenta instagram_basic y pages_show_list para este flujo; pages_read_engagement puede ser necesario según las consultas de tu proyecto.

## Tokens de larga duración

1. Ir a https://developers.facebook.com/apps
2. Seleccionar la aplicación
3. Busca App settings → Basic (Configuración de la aplicación → Básica).
4. Localiza App Secret.
5. Convertir el token con  PowerShell

```
$appId = "1442184617734400"
$appSecret = Read-Host "Introduce tu App Secret"
$token = Read-Host "Introduce tu token actual"
$url = "https://graph.facebook.com/v27.0/oauth/access_token"
$response = Invoke-RestMethod -Method Get -Uri $url -Body @{
    grant_type = "fb_exchange_token"
    client_id = $appId
    client_secret = $appSecret
    fb_exchange_token = $token
}
$response | Format-List
```
## Comprobar token

https://developers.facebook.com/tools/debug/accesstoken

