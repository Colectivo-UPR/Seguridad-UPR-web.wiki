### 1. Crear incidente

**POST** _/create-incident_

Esta ruta permite a los usuarios crear un incidente. Los parámetros requeridos para crear un incidente son: _title_, _message_, _message_, _faculty_, _lat_, _lon_.

**Ejemplo CURL**

    curl -X POST -H "Authorization: Token <token>"  -H "Content-Type: application/json" -d '{"title":"<titulo>", "message":"<mensaje>", "faculty":"<facultad>","lat":<latitud>, "lon":<longitud>}' https://web.api.url:<port>create-incident

**Ejemplo Response**
    
    

### 2. Obtener lista de incidentes

#### 2.a Incidentes sin ordenar

**GET** _/incidents/_

Esta ruta permite al cliente obtener la lista de incidentes creados por el usuario.

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/incidents/

**Ejemplo Response**

    {
    "count": 4,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "owner": "colectivo@upr.edu",
            "title": "Robo en Ciencia de Computos",
            "pub_date": "2014-12-11T09:19:58.734Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robate este!",
            "faculty": "Ciencia de Computos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 2,
            "owner": "colectivo@upr.edu",
            "title": "Robo departamento Ciencia de Computos",
            "pub_date": "2014-12-11T09:22:13.691Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robate este! otro",
            "faculty": "Ciencia de Computos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 3,
            "owner": "colectivo@upr.edu",
            "title": "Robo en Ciencia de Computos",
            "pub_date": "2014-12-11T09:22:28.170Z",
            "incident_date": "2014-11-25T02:43:30Z",
            "message": "Robate este! otro este tambien",
            "faculty": "Ciencia de Computos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 4,
            "owner": "colectivo@upr.edu",
            "title": "Robo en CCOM",
            "pub_date": "2014-12-17T21:47:15.844Z",
            "incident_date": "2014-12-17T02:43:30Z",
            "message": "Asalto",
            "faculty": "Ciencia de Computos",
            "lat": 18.407633,
            "lon": -66.046349
        }
    ]
}

#### 2.b Incidentes ordenados.

**GET:** _/incidents/?ordering=-incident\_date_

También se puede añadir al final del url el parametro de _ordering=incident\_date_ de esta forma se devuelve la lista de incidentes ordenada por fecha de incidente.

**Ejemplo CURL**

    curl -X GET -H "Content-Type: application/json" -H "Authorization: Token <token>" 127.0.0.1:8000/incidents/?ordering=-incident_date

**Ejemplo Response**

    {
    "count": 4,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 4,
            "owner": "colectivo@upr.edu",
            "title": "Robo en CCOM",
            "pub_date": "2014-12-17T21:47:15.844Z",
            "incident_date": "2014-12-17T02:43:30Z",
            "message": "Asalto",
            "faculty": "Ciencia de Computos",
            "lat": 18.407633,
            "lon": -66.046349
        },
        {
            "id": 1,
            "owner": "colectivo@upr.edu",
            "title": "Robo en Ciencia de Computos",
            "pub_date": "2014-12-11T09:19:58.734Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robate este!",
            "faculty": "Ciencia de Computos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 2,
            "owner": "colectivo@upr.edu",
            "title": "Robo departamento Ciencia de Computos",
            "pub_date": "2014-12-11T09:22:13.691Z",
            "incident_date": "2014-11-25T02:43:30.540Z",
            "message": "Robate este! otro",
            "faculty": "Ciencia de Computos",
            "lat": 18.407633,
            "lon": 66.044355
        },
        {
            "id": 3,
            "owner": "colectivo@upr.edu",
            "title": "Robo en Ciencia de Computos",
            "pub_date": "2014-12-11T09:22:28.170Z",
            "incident_date": "2014-11-25T02:43:30Z",
            "message": "Robate este! otro este tambien",
            "faculty": "Ciencia de Computos",
            "lat": 18.407633,
            "lon": 66.044355
        }
    ]
}

#### 2.c Incidentes solo una instancia

**GET:** _/incidents/<incident id>

En esta ruta se puede obtener una instancia de incidente, identificada por su <incident id>

**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/incidents/1