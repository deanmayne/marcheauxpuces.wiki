
```
{
    entities: {
        users: {
            1: {
                id: 1,
                    name: "Dean",
                        username: "deanmayne",
                            password_digest: "oifugobergdofoihudgef",
                                session_token: "b4j5iuy4gr4iu8yrugh",
                },
        },
        products: {
            1: {
                id: 1,
                    name: "Eiffel Tower",
                        description: "This needs no description",
                            shipping_cost: true / false,
                                location: "Paris, FR",
                                    owner_id: 1,
                    },
        },
        reviews: {
            1: {
                id: 1,
                    body: "unlike anything you've ever seen !",
                        rating: 5,
                            author_id: 1,
                                product_id: 1,
                    },
        },
        carts: {
            1: {
                id: 1,
                    product_id: 1,
                        cart_id: 1,
                            shopper_id: 1,
                                quantity: 1, 

                },
        },
    },

    UI: {
        loading: true / false,
            modalOpen: true / false,
        },

    session: {
        currentUserId: 1,
        },

    errors: {
        userErrors: ["Login information incorrect."],
            sessionErrors: ["Not an active user session."],
                productErrors: ["This product is no longer available."],
                    reviewErrors: ["Please fill in all required review details."],
                        cartErrors: ["Cart is empty !"],

        }


}
```