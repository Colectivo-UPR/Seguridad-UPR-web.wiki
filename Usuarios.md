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

### 3. Obtener lista de usuarios staff

**GET:** _/staff-users/_

En esta ruta se puede obtener la lista de usuarios que son staff

**Ejemplo CURL**

    curl GET -H "Authorization: Token <token>" 136.145.181.112:8080/staff-users/

**Ejemplo Response**

    {
    "count": 2, "next": null, "previous": null, "results": 
    [
    {"id": 3, "email": "staff1@gmail.com", "first_name": null, "last_name": null, "password": "pbkdf2_sha256$12000$ehGTDu5p3MpS$hEGsLJHiE/JosyRP8ea0J8OL1kk9hUEXSQHgQrv17/A="},
    {"id": 4, "email": "staff2@gmail.com", "first_name": null, "last_name": null, "password": "pbkdf2_sha256$12000$G07kz0Dd71CQ$pgH6UWXYfQvs577gU3KJakPs9sJD/qdiBOB0gipH/SY="}
    ]
    }

### 4. Editar usuarios staff (Solo usuario admin)

**GET,PUT,PATCH,DELETE:** _/edit-staff-users/<#user id>/_

Esta ruta dado un #id de usuario se puede modificar una instancia de usuario. Solo un usuario administrador puede acceder esta ruta.

    