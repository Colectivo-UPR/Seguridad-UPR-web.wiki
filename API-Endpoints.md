# New Registration

_/rest-auth/registration/  **(POST)**_

* email (email)
* password1 (string)
* password2 (string)

> Note: password length must be greater than 6.

####Response

This end-point will return a user object with email,username,first_name, last_name fields.

    {
    "username": "",
    "email": "email@example.com",
    "first_name": null,
    "last_name": null
    }

___

# Login

_/rest-auth/login/ **(POST)**_

* username (string)
* password (string)

####Response

This endpoint will return the key of the user, that's the token of the user.

    {
    "key": "token"
    }

# Password Reset

This endpoint allows user to change their password

_/rest-auth/password/reset/ **(POST)**_

 * email (string)

Ejemplo CURL

    curl -X POST -H "Content-Type: application/json" -d '{"email": <email>}' api.url.com/rest-auth/password/reset/