# BACK-END ROUTES:
 - GET / - Splash Page
 - POST /login - user can login
 - POST /signup - user can sign up
 - GET /:userId/inventory - Main page with full list of inventory items
 - GET /:userId/inventory/products - displays full product inventory
 - GET/:userId/inventory/items - displays full item inventory
 - POST /:userId/inventory/newitem - adds new item to inventory
 - PATCH /:userId/inventory/:itemId - Edit item quantity/description/category
 - DELETE /:userId/inventory/:itemId - delete an item from inventory
 - POST /:userId/inventory/newproduct - adds new product to inventory
 - PATCH /:userId/inventory/:productId - Edit product item quantity/description/category
 - DELETE /:userId/inventory/:productId - delete a product from inventory



# FRONT-END ROUTES:
- POST /:itemId - add an item
- DELETE /:itemId - delete an item
- PATCH /:productId - update an item
- POST /:itemId/:noteId - Create a note for an item
- DELETE /:itemId/:noteId - Delete note for item
- GET /items - displays all items
- POST /:productId - add a product
- DELETE /:productId - delete a product
- PATCH /:productId - update a product
- POST /:productId/:noteId - Create a note for an product
-  DELETE /:productId/:noteId - Delete note for product
-  GET /products - displays all products