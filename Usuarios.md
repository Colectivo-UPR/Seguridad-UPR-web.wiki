### 1. Registrar usuario:

**POST** _/register_

En esta ruta se pueden crear usuarios con el método POST, los parámetros necesarios son _email_ que es el email del usuario, _first\_name_, _last\_name_ y _password_ Donde el tipo de dato es strings. Los parametros requeridos son el username y el password solamente.

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -d '{"email":"<email>","first_name":"<nombre>","last_name":"<apellido>","password":"<password>"}' https://web.api.url:<port>/register

**Ejemplo Response**

    {"id": #id, "email": "user@example.com", "first_name": "firstname", "last_name": "lastname", "password": "password"}

### 2. Registrar usuario web-admin: (Solo usuario admin)

Esta ruta puede crear usuarios con el método POST, los parámetros son email_ que es el email del usuario, _first\_name_, _last\_name_ y _password_ Donde el tipo de dato es strings. Los parámetros requeridos son el username y el password solamente aunque también se puede enviar first_name y last_name.

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -H "Authorization: <token>" -d '{"email": "user@example.com", "password": "password"}'  server.ip.address:port#/register-staff

**Ejemplo Response**

    {"id": #id, "email": "user@example.com", "first_name": "firstname", "last_name": "lastname", "password": "password"}

### 3. Editar usuarios (Solo usuario admin)

**GET,PUT,PATCH,DELETE:** _/edit-user/<#user id>/_

Esta ruta dado un #id de usuario se puede modificar una instancia de usuario. Solo un usuario administrador puede acceder esta ruta.

    