## Goals
* The scope for iteration 3 is to get login functionality incorporated into the app and have certain features available depending on the type of user logged in (admin, basic registered user). We accomplish this by doing the following:
    * Create necessary tables for users (thinking one User table with type column to determine if admin or basic registered user)
    * Create model, controller, and DAL for User
    * Allow both kinds of users (admin, basic) to create recipes
    * Basic registered users can only edit and delete the recipes that they created
    * Admins can edit any recipes no matter who created them and they may also delete any recipe
    * Admins maintain (ie add, edit, or delete) any basic registered user
    * Registered users may save their favorite recipes and view that list
    * Create test cases for both types of users (make sure they can add, edit, and delete what they are supposed to)

## Completed Items
* See the calorie count for each recipe (User Story 6)
* See if a recipe is vegetarian or not (User Story 19)
* Edit my own recipes (User Story 3)
* Create, update, and delete recipes (User Story 1)
* Save, remove, and view my favorite recipes (User Story 8)

## Credits
* Bharti - Add Recipe UI, Login UI, Register User UI, Change Password, User Favorites UI
* Cody - Update Recipe UI, Delete Recipe UI, , Add Recipe to Favorites UI, Remove Recipe From Favorites UI, documentation
* Greg - Model, Controller, DAL logic for adding recipe, adding user, add favorite recipe, remove favorite recipe, retrieve favorite recipes, update recipe, and delete recipe

## Login Information (username = password)
* admin = admin (Admin)
* greg = databaseadmin (Admin)
* cody = repomanager (Admin)
* bharti = scrummaster (Admin)
* duane = professor
* joe = bob
* jill = jack
* leroy = jenkins
* test = test

## Filtering Logic
* A user may filter out allergens, meaning when they select an allergen from the dropdown, they will only see recipes that don't have that allergen or food type in them
* All other filter options are a filtering-in, meaning that whatever the user selects for the other dropdown, they will see the recipes that include whatever their selection is

## Test Report
* [Iteration 3 Test Report](https://docs.google.com/spreadsheets/d/1ER5pNTJ_ZcPJ97L_8BZ-1KnNvl8y-NkDFvQPYZuJeRE/edit?usp=sharing)

## Known Bugs
* My Favorites link still displays after user has been logged off
* When filtering by either meal type, ingredients, or ethnicity, it displays all of the recipes that do not have that selected filter. For instance, if I filter by Dessert meal type, it will display all the recipes that are not desserts or that may have more than one meal type. 
* To piggy back off of that, when a recipe has more than one meal type, that recipe is not properly filtered. As a combined example, if we have 2 recipes where one has Dessert and Snack as meal types and the other as just Dessert, and we filter by Dessert meal type, the former will be shown still even though one of it's meal types is Dessert and the later will be excluded (which is circling back to the first bug above). 
    * The expected results are when we have 2 recipes where one has Dessert and Snack as meal types and the other as just Dessert, and we filter by Dessert meal type, both recipes should be displayed.

## Next Three Features
* Filtering after searching
* Have registered users add ingredients to a shopping list
* Admins to add, update, and remove any registered user

## Notes
* Add recipe and update recipe took longer than expected as we kept running into issues the more we tested each

