### 1. Obtener lista de alertas

#### 1a. Sin ordenar

**GET:** _/alerts/_

Esta ruta devuelve todas las alertas.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/alerts/

**Ejemplo Response**

    {
    "count": 6,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:05.037Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 2,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:08.374Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 3,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:09.029Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 4,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:09.629Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 5,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:10.278Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 6,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:11.829Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        }
    ]
}

#### 1b. Ordenadas por fecha

**GET:** _/alerts/?ordering=-pub\_date_

En esta ruta puedes recibir las alertas ordenadas por fecha de publicación

**Ejemplo CURL**

    

**Ejemplo Response**

    {
    "count": 8,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 8,
            "title": "Telefono UPR",
            "pub_date": "2014-12-18T02:43:32.413Z",
            "incident_date": "2014-12-26T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 7,
            "title": "Telefono UPR",
            "pub_date": "2014-12-18T02:41:54.090Z",
            "incident_date": "2014-12-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 6,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:11.829Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 5,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:10.278Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 4,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:09.629Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 3,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:09.029Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 2,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:08.374Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 1,
            "title": "Telefono UPR",
            "pub_date": "2014-12-17T01:46:05.037Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robo en el Parking de Profesores",
            "faculty": "Ciencia de Cómputos",
            "lat": 18.407633,
            "lon": 66.044355
        }
    ]
}

### 2. Crear una Alerta (Solo usuario admin)

**POST:** _/create-alert/_

Esta ruta crea una Alerta

**Ejemplo CURL**

    curl -X POST -H "Content-Type: application/json" -H "Authorization: Token <token>" -d '{"lat": 18.407633, "message": "Robo en el Parking de Profesores", "faculty": "Ciencia de Cómputos", "lon":66.044355, "title": "Telefono UPR", "incident_date":"2014-11-25 02:43:30.540674"}' 127.0.0.1:8000/create-alert/

### 3. Editar una alerta (Solo usuario admin)

**GET,POST,PUT,HEAD:** _/edit-alert/<# id alerta>/_