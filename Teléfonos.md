### 1. Obtener lista de teléfonos

**GET** _/phones/_

Esta ruta permite al cliente obtener la lista de teléfonos.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/phones/

**Ejemplo Response**


### 2. Crear Telefonos

**POST** /create-phone/

Esta ruta permite crear un telefono para un usuario administrador

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -H "Autho7f4f48e1bdb3fcb2f8" -d '{"lat": 18.407633, "description": "Telefono en el Parking de Profesores", "place": "Ciencia de Cómputos", "lon":66.044355, "title": "Telefono UPR"}' 127.0.0.1:8000/create-phone/