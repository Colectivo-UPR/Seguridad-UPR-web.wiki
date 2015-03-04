### 1. Obtener lista de servicios

**GET** _/services/_

Esta ruta devuelve todos los servicios de emergencia con su información.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token> https://web.api.url:<port>/services/

**Ejemplo Response**

    {
    "count": 5,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "name": "Cuartel Río Piedras",
            "telephone": "7872124565"
        },
        {
            "id": 2,
            "name": "Cuartel Río Piedras",
            "telephone": "7877650841"
        },
        {
            "id": 3,
            "name": "Test",
            "telephone": "1234567890"
        },
        {
            "id": 4,
            "name": "Testn",
            "telephone": "1234567890"
        },
        {
            "id": 5,
            "name": "Testnth",
            "telephone": "1112223333"
        }
        ]
    }

### 2. Crear un servicio (Solo usuario admin)

**POST:** _/create-service/_

En esta ruta se puede crear un servicio.

**Ejemplo CURL**
    
    curl -X POST -H "Content-Type: application/json" -H "Authorization: Token <token>" -d '{"name":"Cuartel Río Piedras","telephone":"7877650841"}' server.ip.addrs.com:#port/create-service/


**Ejemplo Response**

    {
    "id": 2,
    "name": "Cuartel Río Piedras",
    "telephone": "7877650841"
    }

### 3. Editar un servicio (Solo usuario admin)

**GET,PUT,PATCH,DELETE:** _/edit-service/<# service-id>/_

En esta ruta se puede modificar un servicio dado el id de la instancia.

** Ejemplo Curl **
En este ejemplo editamos el servicio con id=2

    curl -X PUT -H "Content-Type: application/json" -H "Authorization: Token <token>" -d '{"name":"Policía Río Piedras","telephone":"7877650841"}' http://www.example.com:8080/edit-service/2/

** Ejemplo de Response **

    {
    "id": 2,
    "name": "Policía Río Piedras",
    "telephone": "7877650841"
    }