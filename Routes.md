# BACK-END ROUTES:
1. GET / - Splash Page
2. POST /login - user can login
3. POST /signup - user can sign up
4. GET /:userid/inventory - Main Page with full list of inventory items
5. POST /:userId/inventory/:itemId - Edit product item quantity/description/category



# FRONT-END ROUTES:
1. POST /:itemId - add an item
2. DELETE /:itemId - Delete an item
3. POST /:itemId/:commentId - Create a note for an item
4. DELETE /:itemId/:commentId - Delete comment for item