### 1. Obtener lista de alertas

**GET:** _/alerts/_

Esta ruta devuelve todas las alertas.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/alerts/

**Ejemplo Response**


### 2. Crear una Alerta (Solo usuario admin)

**POST:** _/create-alert/_

Esta ruta crea una Alerta

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -H "Authorization: Token <token>" -d '{"lat": 18.407633, "message": "Robo en el Parking de Profesores", "faculty": "Ciencia de Cómputos", "lon":66.044355, "title": "Telefono UPR", "incident_date":"2014-11-25 02:43:30.540674"}' 127.0.0.1:8000/create-alert/

### 3. Editar una alerta (Solo usuario admin)

**GET,POST,PUT,HEAD:** _/edit-alert/<# id alerta>/_