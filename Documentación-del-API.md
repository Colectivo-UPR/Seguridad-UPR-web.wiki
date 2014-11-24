## Descripción y ejemplos de rutas del API

### 1. Registrar usuario en el server:

**POST** to _/register_

En esta ruta se pueden crear usuarios con el método POST, los fields necesarios son _username_, _first\_name_, _last\_name_, _password_, _email_ y _telephone_. Donde el tipo de dato es strings.

**Ejemplo CURL:**

    curl -X POST -H "Content-Type: application/json" -d '{"username":"<nombre-usuario>","first_name":"    <nombre>","last_name":"<apellido>","password":"<password>","email":"<email>","telephone":"<telefono>"}' https://web.api.url:<apiport>/register

### 2. Authenticar para recibir un token para un usuario

**POST** to _/api-token-auth_

En esta ruta se puede recibir un token valido con el método POST, los necesarios son _username_, _password_. Donde el tipo de dato es strings.

**Ejemplo CURL:**

    curl -X POST -H "Content-Type: application/json" -d '{"username":"<username>","password":"<password>"}' https://web.api.url:<apiport>/api-token-auth/
