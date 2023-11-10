## Repository rules
### General rules


* Task management will be done from GitHub Projects.


* All issues must be related to a branch.


### Branch rules


* The structure to be used will be the following: `[type]/[description]` e.g. `feature/search-products`.


* The types to be used will be the following:


  * **feature:** Branches with the `feature/` prefix are used to develop new functionality or features in the project. Example `feature/add-comments`.


  * **fix:** Branches with the prefix "fix/" are used to fix bugs or problems in existing code. Example `fix/correct-authentication`.


### Commit rules


* The structure to be used will be the following: `[Verb] [description]` e.g. `Implement product search`.


* The verbs to be used will be the following:

  * **Implement:** is used when you are adding a new functionality or feature that did not previously exist in the project. Example `Implement product search`.

  * **Fix:** is used when fixing an error or bug in existing code. This may include fixing bugs, fixing unexpected behavior, or making adjustments to make the code work correctly. Example `Fix validation error in registration form`.

  * **Delete:** is used when you are removing code, files or functionality from your project. This may be necessary if you are cleaning up obsolete code, getting rid of features that are no longer needed, or performing a major refactoring. Example `Remove deprecated authentication function`.

  * **Update:** is used when you are making changes that do not fall directly into the categories of fix, deploy or remove, but are still modifying existing code in some way. These can be dependency updates, performance improvements, design changes, among others. Example `Updating third party libraries to fix vulnerabilities`.

## Rules for controllers

* Names will be with PascalCase e.g. `UserController.php`.
* Do not echo in a controller.
* Methods must be named with cammelCase, must have return type and if there are parameters what type are they.

   ```php
   public function update(string $id): View {}
   ```
* If something will be sent to the view, it must be mediated by `$viewData` which is an array, unless it is session data (alerts).

## Rules for models

* Do not use a setter for the id.
* Define the class attributes in a comment of this style:

   ```php

    /**
     * TOY ATTRIBUTES
     * $this->attributes['id'] - string - contains the primary key of the pet (id)
     * $this->attributes['model'] - string - contains the model of the toy
     * $this->attributes['image'] - string - contains path to the toy image
     * $this->attributes['description'] - string - contains toy description
     * $this->attributes['price'] - float - contains price of the toy
     * $this->attributes['stock'] - int - contains the toy stock
     * $this->attributes['created_at'] - string - contains the date of toy creation
     * $this->attributes['updated_at'] - string - contains when the toy was updated
     */

   ```

* All methods must be named with cammelCase, must have return type and if there are parameters what type are they.

   ```php
   public function setToyId(string $id): void {}
   ```
* Getters must be made to `created_at` and `updated_at`.
* Attributes have to be consistent with the class diagram.

## Rules for views

* All administrator views extend from `layouts.admin`.
* All user views must extend from `layouts.app`.
* All views must be from blade.
* Do not open and close PHP tags in the views.
* When accessing the elements of an object you must use getters e.g. `$toy->getId()`.
* All texts must be in lang.
* Everything will be done through CSS files, no `style` tags.

## Rules for routes

* Every route must be associated with a method of a controller.
* Do not use functions in routes.

## Rules for CSS

* Everything related to admin views will be placed in `admin.css`.
* Everything related to user views will be placed in `app.css`.
* Everything related to the cards (mainly product cards) will be placed in `card.css`.

## Rules for Lang

* Everything concerning admin views will be placed in `admin.php` both in `en` and `es`.
* Everything about user views will be put in `app.php` in both `en` and `en`.