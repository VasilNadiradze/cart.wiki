URL : localhost:8000/api/login

Middleware : 

Controller : Api\Auth\AuthController

Method : login()

Test : Feature\LoginTest

Methods : user_can_login_with_valid_credentials(), user_cannot_login_with_invalid_credentials()

Form Request : LoginRequest

request : {
    "email" : "iondricka@example.net",
    "password" : "password"
}

response : {
    "token": "3|laravel_sanctum_VPBzozTnddFiUHKeyHRb6AjkISlQv9W6bsfjkTWkea6cd079"
}
