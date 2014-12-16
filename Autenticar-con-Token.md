Autenticación para API token

**POST** _/api-token-auth_

En esta ruta se puede recibir un token valido con el método POST, los parametros necesarios son _username_, _password_. Donde el tipo de dato es strings.

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -d '{"username":"<username>","password":"<password>"}' https://web.api.url:<port>/api-token-auth/

Esto devuelve un token que puede ser utilizado por el usuario para las demás rutas que aparecerán a continuación,

**Ejemplo Response**
    
    {"token": "token"}