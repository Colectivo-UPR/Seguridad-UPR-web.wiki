### 1. Registrar usuario:

**POST** _/register_

En esta ruta se pueden crear usuarios con el método POST, los parametros necesarios son _username_ que es el email del usuario, _first\_name_, _last\_name_ y _password_ Donde el tipo de dato es strings. Los parametros requeridos son el username y el password solamente.

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -d '{"username":"<email>","first_name":"    <nombre>","last_name":"<apellido>","password":"<password>"}' https://web.api.url:<port>/register