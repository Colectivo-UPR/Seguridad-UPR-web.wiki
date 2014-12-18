### 1. Crear incidente

**POST** _/create-incident_

Esta ruta permite a los usuarios crear un incidente. Los parámetros requeridos para crear un incidente son: _title_, _message_, _message_, _faculty_, _lat_, _lon_.

**Ejemplo CURL**

    curl -X POST -H "Authorization: Token <token>"  -H "Content-Type: application/json" -d '{"title":"<titulo>", "message":"<mensaje>", "faculty":"<facultad>","lat":<latitud>, "lon":<longitud>}' https://web.api.url:<port>create-incident

**Ejemplo Response**
    

### 2. Obtener lista de incidentes

**GET** _/incidents/_

Esta ruta permite al cliente obtener la lista de incidentes creados por el usuario. También se puede añadir al final del url el parametro de _ordering=incident\_date_ de esta forma se devuelve la lista de incidentes ordenada por fecha de incidente.

**Ejemplo CURL**

    curl -X GET -H "Content-Type: application/json" -H "Authorizatiof48e1bdb3fcb2f8" 127.0.0.1:8000/incidents/?ordering=incident\_date\_
**Ejemplo CURL**

    curl -X GET -H "Authorization: Token <token>" https://web.api.url:<port>/incidents/

**Ejemplo Response**