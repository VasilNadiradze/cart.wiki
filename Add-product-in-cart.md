URL : localhost:8000/api/add_to_cart

Middleware: auth:sanctum

Controller : Api\CartController

Method : add()

Test : Feature\CartTest

Method : user_can_add_item_to_cart()

Form Request : AddToCartRequest

request : {
    "product_id" : 1
}

response : {
    "message": "Product added successfully"
}
