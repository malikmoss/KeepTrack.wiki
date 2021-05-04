# BACK-END ROUTES:
1. GET /home - Main Page with full list of invertory items
2. GET /:itemId - Edit product item quantity/description/category
3. GET /category/:categoryId - Displays inventory organized by category

# FRONT-END ROUTES:
1. POST /:itemId - add an item
2. DELETE /:itemId - Delete an item
3. POST /:itemId/:commentId - Create a note for an item
4. DELETE /:itemId/:commentId - Delete comment for item
5. POST /:categoryId - Create a new inventory category
6. DELETE /:categoryId - Delete an inventory Category
