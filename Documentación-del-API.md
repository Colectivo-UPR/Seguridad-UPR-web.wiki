## Rutas del API para clientes

### 1. Registrar usuario:

**POST** _/register_

En esta ruta se pueden crear usuarios con el método POST, los parametros necesarios son _username_, _first\_name_, _last\_name_, _password_, _email_ y _telephone_. Donde el tipo de dato es strings.

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -d '{"username":"<nombre-usuario>","first_name":"    <nombre>","last_name":"<apellido>","password":"<password>","email":"<email>","telephone":"<telefono>"}' https://web.api.url:<apiport>/register

### 2. Autenticación para API token

**POST** _/api-token-auth_

En esta ruta se puede recibir un token valido con el método POST, los parametros necesarios son _username_, _password_. Donde el tipo de dato es strings.

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -d '{"username":"<username>","password":"<password>"}' https://web.api.url:<apiport>/api-token-auth/

Esto devuelve un token que puede ser utilizado por el usuario para las demás rutas que aparecerán a continuación,

**Ejemplo Response**
    
    {"token": "token"}

### 4. Crear incidente

**POST** _/create-incident_

Esta ruta permite a los usuarios crear un incidente. Los parámetros requeridos para crear un incidente son: _title_, _message_, _message_, _faculty_, _lat_, _lon_.

**Ejemplo CURL**

    curl -X POST -H "Authorization: Token <token>"  -H "Content-Type: application/json" -d '{"title":"<titulo>", "message":"<mensaje>", "faculty":"<facultad>","lat":<latitud>, "lon":<longitud>}' https://web.api.url:<apiport>create-incident

    

### 5. Obtener lista de incidentes

**GET** _/incidents/_

Esta ruta permite al cliente obtener la lista de incidentes creados por el usuario.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" http://127.0.0.1:8000/incidents/

**GET** _/incidents/\<pk\>_

Esta ruta permite obtener un incidente dado su <id> en el url. El usuario solo podrá obtener la información si es el _owner_ del incidente.

    curl -X GET -H "Authorization: Token <token>" http://127.0.0.1:8000/incidents/


### 6. Obtener lista de teléfonos

### 7. Obtener lista de reportes

### 8. Obtener lista de servicios