## Rutas del API para clientes

### 1. Registrar usuario:

**POST** _/register_

En esta ruta se pueden crear usuarios con el método POST, los parametros necesarios son _username_, _first\_name_, _last\_name_, _password_, _email_ y _telephone_. Donde el tipo de dato es strings.

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -d '{"username":"<nombre-usuario>","first_name":"    <nombre>","last_name":"<apellido>","password":"<password>","email":"<email>","telephone":"<telefono>"}' https://web.api.url:<port>/register

### 2. Autenticación para API token

**POST** _/api-token-auth_

En esta ruta se puede recibir un token valido con el método POST, los parametros necesarios son _username_, _password_. Donde el tipo de dato es strings.

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -d '{"username":"<username>","password":"<password>"}' https://web.api.url:<port>/api-token-auth/

Esto devuelve un token que puede ser utilizado por el usuario para las demás rutas que aparecerán a continuación,

**Ejemplo Response**
    
    {"token": "token"}

### 4. Crear incidente

**POST** _/create-incident_

Esta ruta permite a los usuarios crear un incidente. Los parámetros requeridos para crear un incidente son: _title_, _message_, _message_, _faculty_, _lat_, _lon_.

**Ejemplo CURL**

    curl -X POST -H "Authorization: Token <token>"  -H "Content-Type: application/json" -d '{"title":"<titulo>", "message":"<mensaje>", "faculty":"<facultad>","lat":<latitud>, "lon":<longitud>}' https://web.api.url:<port>create-incident

**Ejemplo Response**
    

### 5. Obtener lista de incidentes

**GET** _/incidents/_

Esta ruta permite al cliente obtener la lista de incidentes creados por el usuario.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/incidents/

**Ejemplo Response**

### 6.a Obtener lista de teléfonos

**GET** _/phones/_

Esta ruta permite al cliente obtener la lista de teléfonos.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/phones/

**Ejemplo Response**


### 6.b Crear Telefonos

**POST** /create-phone/

Esta ruta permite crear un telefono para un usuario administrador

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -H "Autho7f4f48e1bdb3fcb2f8" -d '{"lat": 18.407633, "description": "Telefono en el Parking de Profesores", "place": "Ciencia de Cómputos", "lon":66.044355, "title": "Telefono UPR"}' 127.0.0.1:8000/create-phone/

### 7.a Obtener lista de reportes

**GET** _/reports/_

Esta ruta lista todos los reportes.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/reports/

**Ejemplo Response**

### 7.b Editar, Borrar una instancia de reporte.

**GET, PUT, PATCH, DELETE** _/edit-report/<#id reporte>/_

Utilizado para leer-editar-borrar una instancia que representa un reporte.
### 8. Obtener lista de servicios

**GET** _/services/_

Esta ruta devuelve todos los servicios de emergencia con su información.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token> https://web.api.url:<port>/services/

**Ejemplo Response**

### 9. Obtener lista de alertas

Esta ruta devuelve todas las alertas.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/alerts/

**Ejemplo Response**