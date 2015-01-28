### 1. Obtener lista de reportes

**GET** _/reports/_

Esta ruta lista todos los reportes.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/reports/

**Ejemplo Response**

    {
    "id": 1, 
    "title": "Robo en Ciencia de Computos", 
    "pub_date": "2015-01-28T15:56:34.928Z", 
    "message": "Asalto a estudiante en la biblioteca", 
    "faculty": "Ciencias Naturales", 
    "lat": 18.407633, 
    "lon": 66.044355
    }

### 2. Editar, Borrar una instancia de reporte.

**GET, PUT, PATCH, DELETE** _/edit-report/<#id reporte>/_

Utilizado para leer-editar-borrar una instancia que representa un reporte.