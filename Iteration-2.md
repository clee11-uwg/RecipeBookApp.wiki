## Goals
* The overall goal is to display recipe details of a recipe when it is clicked on, search for a recipe by name (at least), set up unit tests for the methods within the models and controllers, and filter list of recipes based on allergens. We accomplish this by doing the following:
    * Once a recipe is clicked on, display that recipe's details (cookware, instruction, ingredients)
    * Adding text box and button to GUI
    * Having the DAL search the database for the input from the user via the search text box
    * Add a dropdown of different allergens to stay away from and update the recipe list that dont have the selected allergen
    * Set up a testing framework such as Moq and unit test the methods from the model and controller classes

## Completed Items
* See the steps required for each recipe (User Story 12)
* View a complete list of ingredients for each recipe (User Story 9)
* View a complete list of cookware for each recipe (User Story 16)
* View what allergens a recipe might have (User Story 18)
* See the recipes broken into various categories (User Story 4)

## Credits
* Bharti - Filtering UI
* Cody - Recipe Details UI
* Greg - Model, Controller, DAL logic for filtering and recipes details features

## Filtering Logic
* A user may filter out allergens and food types, meaning when they select an allergen from the dropdown, they will only see recipes that don't have that allergen or food type in them
* All other filter options are a filtering-in, meaning that whatever the user selects for the other dropdown, they will see the recipes that include whatever their selection is

## Test Report
* [iteration 2 Test Report](https://docs.google.com/spreadsheets/d/1mAb12_6sp9qDJ-v6Dv83f67YNLu2_drIUASQPFGSGlg/edit?usp=sharing)

## Iteration 3 Scope Statement
* The scope for iteration 3 would be to get login functionality incorporated into the app and have certain features available depending on the type of user logged in (admin, basic registered user)

## Initial Issues for Iteration 3
* Create necessary tables for users (thinking one User table with type column to determine if admin or basic registered user)
* Create model, controller, and DAL for User
* Allow both kinds of users (admin, basic) to create recipes
* Basic registered users can only edit and delete the recipes that they created
* Admins can edit any recipes no matter who created them and they may also delete any recipe
* Admins maintain (ie add, edit, or delete) any basic registered user
* Registered users may save their favorite recipes and view that list
* Create test cases for both types of users (make sure they can add, edit, and delete what they are supposed to)
