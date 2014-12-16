### 1. Registrar usuario:

**POST** _/register_

En esta ruta se pueden crear usuarios con el método POST, los parametros necesarios son _username_, _first\_name_, _last\_name_, _password_, _email_ y _telephone_. Donde el tipo de dato es strings.

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -d '{"username":"<nombre-usuario>","first_name":"    <nombre>","last_name":"<apellido>","password":"<password>","email":"<email>","telephone":"<telefono>"}' https://web.api.url:<port>/register