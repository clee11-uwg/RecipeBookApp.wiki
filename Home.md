# Recipe Book Product Wiki
## Product Overview
_This project will be a recipe book desktop Windows application. It is for anyone that likes to cook but has trouble organizing their respective recipes. It will allow users to manage recipes and view them in detail. Each recipe will consist of a name, a picture of the final product (optional), a brief description, ingredients, serving sizes, difficulty level, and the steps to make the dish. Each recipe can have many categories, such as diet type (low carb, high protein, keto, etc), ethnic cuisine type (Latin food, Italian, Greek, etc), and others. There will be a filter(s) on the recipe list page to allow the user to filter based on ethnic cuisine type, diet type, etc. Registered users may also create or edit any of their own recipes. They may not edit recipes that they did not create themselves._

## Vision Statement
_To create a Recipe App for Windows that can quickly and efficiently find any recipe, whether it is by name, ingredients, cultural origin, allergens, nutrition, kitchenware, etc., etc._


### Project Members:
* Bharti Yadav (Scrum Master)
* Cody Lee (Product Owner, Repo Manager)
* Greg Murrell (Database Admin)

### Credits:
* Product Backlog by Bharti Yadav
* Initial Mockup by Cody Lee
* RecipeBook DB ERD by Greg Murrell

### Tools:
* C# with Visual Studio
* MySQL Server

### Goals:
* Iteration 1
    * The overall goal is to display a list of recipes, and their respective details when selected, from the database. We accomplish this by doing the following:
        * Create database
        * Connect the database to the application
        * Display a list of recipes from the database
        * Once a recipe is clicked on, display that recipe's details
* Iteration 2
    * The overall goal is to display recipe details of a recipe when it is clicked on, search for a recipe by name (at least), and filter list of recipes based on allergens. We accomplish this by doing the following:
        * Once a recipe is clicked on, display that recipe's details (cookware, instruction, ingredients)
        * Adding text box and button to GUI
        * Having the DAL search the database for the input from the user via the search text box
        * Add a dropdown of different allergens to stay away from and update the recipe list that dont have the selected allergen

### Documents:
#### [Product-Backlog](https://docs.google.com/spreadsheets/d/1mhpyOU0aKvrqr6cty0KLnjbOrKd98HMIrLbshP_MCUM/edit#gid=0)
#### [EERD](https://user-images.githubusercontent.com/68442012/172078108-66069a27-235a-459c-be5e-3daed5b42f2e.png)
#### [Project Flyer](https://github.com/clee11-uwg/RecipeBookApp/files/8855895/RecipeBookFlyer.pdf)

_All items peer-reviews alongside the author as a team prior to submission_