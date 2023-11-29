All back-end routes begin with "/api". 

- User - User routes begin with "/api/users"
    - "/api/users/" GET
        - returns a list of all users
    - "/api/users/<int:userId>" GET
        - returns a specific user
    - "/api/users/<int:userId>/frogs' GET
        - returns all frogs for sale by a given user
    - "/api/users/<int:userId>/cart' GET
        - returns the shopping cart of a given user
    - "/api/users/<int:userId>/orders" GET
        - returns all orders of a given user

- Frogs- frogs routes begin with "/api/frogs"
    - "/api/frogs/" GET
        - returns all frogs
- "/api/frogs/<:category>" GET
        - returns all frogs for that category
    - "/api/frogs/<int:frogId>"
        - GET returns frogs with the given id
        - PUT updates and returns the given frog
        - DELETE deletes the frog and returns its id
    - "/api/frogs/new" POST
        - creates and returns new frog

* ShoppingCart- Playlist routes begin with "/api/cart"
    - "/api/cart/" GET
        - returns the shopping cart
    - "/api/cart/<int:orderItemId>"
        - returns the specified item in the cart
    - "/api/cart/add" POST
        - adds a orderItem to cart
    - "/api/cart/<int:orderItemId>" PUT
        - PUT updates and returns the specified orderItem
        - DELETE deletes a orderItem and returns the id

