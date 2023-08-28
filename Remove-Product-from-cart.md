URL : localhost:8000/api/delete_from_cart

Middleware: auth:sanctum

Controller : Api\CartController

Method : delete()

Test : Feature\CartTest

Method : user_can_delete_item_from_cart()

Form Request : DeleteFromCartRequest

request : {
    "product_id" : 1
}

response : {
    "message": "Product removed successfully"
}
