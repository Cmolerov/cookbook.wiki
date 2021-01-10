Routes

# User API
|Verb  |Path                        |Description                |
|------|----------------------------|---------------------------|
|GET   |/api/users/:userid          |Gets user profile object   |

# Recipes API
|Verb  |Path                        |Description                |
|------|----------------------------|---------------------------|
|GET   |/api/recipes/:routeId          |Gets recipe object          |
|POST  |/api/recipes/:routeId          |Creates new recipe object   |
|PUT   |/api/recipes/:routeId          |Updates a recipe|
|DELETE|/api/recipes/:routeId          |Deletes a recipe|

# Search API
|Verb  |Path                        |Description                |
|------|----------------------------|---------------------------|
|POST  |/api/search                 |Body is search term. Response is a list of routes |