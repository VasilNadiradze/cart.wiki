URL : localhost:8000/api/cart

Middleware: auth:sanctum

Controller : Api\CartController

Method : getUserCart()

Test : Feature\CartTest

Method : user_can_get_cart_items()


response : {
    "products": [
        {
            "product_id": 5,
            "quantity": 2,
            "price": "20.00"
        },
        {
            "product_id": 2,
            "quantity": 3,
            "price": "15.00"
        },
        {
            "product_id": 1,
            "quantity": 3,
            "price": "593.63"
        }
    ],
    "discount": 10.5
}
