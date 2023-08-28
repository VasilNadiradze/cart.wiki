URL : localhost:8000/api/set_cart_quantity

Middleware: auth:sanctum

Controller : Api\CartController

Method : quantity()

Test : Feature\CartTest

Method : user_can_update_quantity_in_cart()

Form Request : SetCartQuantityRequest

request : {
    "product_id" : 1,
    "quantity" : 3
}

response : {
    "message": "Cart updated successfully"
}
