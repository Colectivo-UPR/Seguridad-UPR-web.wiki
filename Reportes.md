### 7.a Obtener lista de reportes

**GET** _/reports/_

Esta ruta lista todos los reportes.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/reports/

**Ejemplo Response**

### 7.b Editar, Borrar una instancia de reporte.

**GET, PUT, PATCH, DELETE** _/edit-report/<#id reporte>/_

Utilizado para leer-editar-borrar una instancia que representa un reporte.