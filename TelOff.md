GET Official Phones

curl -X GET -H "Authorization: Token abee59a699ebbe5f81b9b682034458546e0783ba" 127.0.0.1:8080/official-phones

GET Official Phones

curl -X GET -H "Authorization: Token 8a38372378d9f10edae1246e8e25230efe363488" 127.0.0.1:8080/edit-official-phone/1/ 

Edit Official Phones

curl -X PUT -H "Content-Type: application/json" -H "Authorization: Token 8a38372378d9f10edae1246e8e25230efe363488" -d '{"official":3 ,"phone_number":"7877650841"}' 127.0.0.1:8080/edit-official-phone/1/

Crear Official Phone

curl -X POST -H "Content-Type: application/json" -H "Authorization: Token 8a38372378d9f10edae1246e8e25230efe363488" -d '{"official_id":3 ,"phone_number":"7877650841"}' 127.0.0.1:8080/create-official-phone