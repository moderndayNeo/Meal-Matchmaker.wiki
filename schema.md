Database Tables

users
- id
- username
- password_digest
- email

has many saved_recipes
has many authored_recipes

recipes
- id
- ingredients
- instructions
- author_id

belongs_to author

saves
- id
- user_id
- recipe_id

belongs to user
belongs to recipe

comments
- id
- author_id
- recipe_id
- rating
- body