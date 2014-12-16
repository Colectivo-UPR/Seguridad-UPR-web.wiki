## Rutas del API para clientes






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