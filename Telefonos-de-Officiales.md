Ruta para ver los telefonos asignados a oficiales

*GET* Official Phones

    curl -X GET -H "Authorization: Token <token>" server.ip.address:8080/official-phones

GET,PUT,PATCH,DELETE Official Phones

    curl -X GET -H "Authorization: Token 8a38372378d9f10edae1246e8e25230efe363488" 127.0.0.1:8080/edit-official-phone/#id-official-phones/ 

Edit Official Phones

    curl -X PUT -H "Content-Type: application/json" -H "Authorization: Token 8a38372378d9f10edae1246e8e25230efe363488" -d '{"official":3 ,"phone_number":"7877650841"}' 127.0.0.1:8080/edit-official-phone/#id-official-phones/

Crear Official Phone

    curl -X POST -H "Content-Type: application/json" -H "Authorization: Token 8a38372378d9f10edae1246e8e25230efe363488" -d '{"official":3 ,"phone_number":"7877650841"}' 127.0.0.1:8080/create-official-phone