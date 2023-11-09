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
* Functions must be named with cammelCase, must have return type and if there are parameter what type are they.
   ````php
   public function update(string $id): View {}
   ```
* If something will be sent to the view, it must be mediated by `$viewData` which is an array, unless it is session data (alerts).

## Reglas para los modelos

1. No usar un un setter para el id.
2. Definir los atributos de la clase en un comentario de este estilo:

   ```php

    /**
     * TOY ATTRIBUTES
     * $this->attributes['id'] - string - contains the pet primary key (id)
     * $this->attributes['model'] - string - contains the toy model
     * $this->attributes['image'] - string - contains the toy image path
     * $this->attributes['description'] - string - contains the toy description
     * $this->attributes['price'] - float - contains the toy price
     * $this->attributes['stock'] - int - contains the toy stock
     * $this->attributes['created_at'] - string - contains when the toy was created
     * $this->attributes['updated_at'] - string - contains when the toy was updated
     */

   ```
3. Todos los métodos se deben nombrar con cammelCase ej.
   ```php
   public function getToyId() {}
   ```
4. Los parametros deben tener el tipo ej. 
   ```php
   public function setToyId(string $id){}
   ```
5. Las funciones deben tener tipo de retorno ej.
   ```php
   public function getToyId(): string {}
   ```
6. Se deben hacer los getters a `created_at` y a `updated_at`.
7. Los atributos tienen que tener coherencia con el diagrama de clases.

## Reglas para las vistas

1. Todas las vistas de administrador extienden de `layouts.admin`.
2. Todas las vistas de usuario deben extender de `layouts.app`.
3. Todas las vistas deben ser de blade.
4. No abrir y cerrar etiquetas PHP en las vistas.
5. Cuando se acceden a los elementos de un objeto se debe usar los getters ej. `$toy->getId()`.
6. Todos los elementos de las vistas deben ser de bootstrap para que la página sea 100% responsive.
7. Todos los textos deben ir en lang.
8. Todo se hará mediante los archivos CSS, no se ponen etiquetas `style`.

## Reglas para las rutas

1. Toda ruta debe estar asociada a un método de un controlador.
2. No usar funciones en las rutas.

## Reglas para el CSS
1. Todo lo referente a las vistas de admin se pondrá en `admin.css`.
2. Todo lo referente a las vistas del usuario se pondrá en `app.css`.
3. Todo lo referente a las tarjetas (de productos sobre todo) se pondrá en `card.css`.

## Reglas para Lang
1. Todo lo referente a las vistas de admin se pondrá en `admin.php` tanto en `es` como en `en`.
2. Todo lo referente a las vistas del usuario se pondrá en `app.php` tanto en `es` como en `en`.