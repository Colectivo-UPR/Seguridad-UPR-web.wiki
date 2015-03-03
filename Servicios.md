### 1. Obtener lista de servicios

**GET** _/services/_

Esta ruta devuelve todos los servicios de emergencia con su información.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token> https://web.api.url:<port>/services/

**Ejemplo Response**

### 2. Crear un servicio (Solo usuario admin)

**POST:** _/create-service/_

En esta ruta se puede crear un servicio.

**Ejemplo CURL**
    
    curl -X POST -H "Content-Type: application/json" -H "Authorization: Token <token>" -d '{"name":"Cuartel Río Piedras","telephone":"7877650841"}' server.ip.addrs.com:#port/create-service/


**Ejemplo Response**

    {"id": 2, "name": "Cuartel R\u00edo Piedras", "telephone": "7877650841"}

### 3. Editar un servicio (Solo usuario admin)

**GET,PUT,PATCH,DELETE:** _/edit-service/<# service-id>/_

En esta ruta se puede modificar un servicio dado el id de la instancia.