Ruta para ver los telefonos asignados a oficiales

**GET** Official Phones

    curl -X GET -H "Authorization: Token <token>" server.ip.address:8080/official-phones

Ruta para crear telefonos de oficiales, se requiere un #id de oficial que es un id de un usuario en nuestra base de datos y un número de telefono.

**GET,PUT,PATCH,DELETE**: */create-official-phone* Official Phones

Ejemplo Curl

    curl -X GET -H "Authorization: Token <Token>" server.ip.address:8080/edit-official-phone/#id-official-phones/ 

Edit Official Phones

    curl -X PUT -H "Content-Type: application/json" -H "Authorization: Token <token>" -d '{"official":3 ,"phone_number":"7877650841"}' server.ip.address:8080/edit-official-phone/#id-official-phones/



Crear Official Phone

    curl -X POST -H "Content-Type: application/json" -H "Authorization: Token <token>" -d '{"official":3 ,"phone_number":"7877650841"}' server.ip.address:8080/create-official-phone