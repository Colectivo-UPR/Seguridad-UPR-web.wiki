### 1. Asignar permisos de staff a usuario (Solo Director Web)
_/staff-permissions/\<user\_email\>/_ **(POST)**

* is_director **(bool)**
* is_shift_manager **(bool)**
* is_official **(bool)**


### 2. Obtener lista de usuarios staff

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

### 3. Editar usuarios staff (Solo usuario admin)

**GET,PUT,PATCH,DELETE:** _/edit-staff-user/<#user id>/_

Esta ruta dado un #id de usuario se puede modificar una instancia de usuario. Solo un usuario administrador puede acceder esta ruta.

    