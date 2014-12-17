### 1. Obtener lista de teléfonos

**GET** _/phones/_

Esta ruta permite al cliente obtener la lista de teléfonos.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/phones/

**Ejemplo Response**


### 2. Crear Telefonos (Solo usuario admin)

**POST** /create-phone/

Esta ruta permite crear un telefono para un usuario administrador

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -H "Autho7f4f48e1bdb3fcb2f8" -d '{"lat": 18.407633, "description": "Telefono en el Parking de Profesores", "place": "Ciencia de Cómputos", "lon":66.044355, "title": "Telefono UPR"}' 127.0.0.1:8000/create-phone/

### 3. Editar Telefono (Solo usuario admin)

**GET,PUT,PATCH,DELETE:** _/edit-phone/<# phone-id>/_

En esta ruta dado un id de telefono en la ruta se puede modificar una instancia de teléfono.