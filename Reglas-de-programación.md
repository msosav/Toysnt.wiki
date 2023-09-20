## Reglas para el repositorio

1. A cada tarea se le debe asignar una issue.
2. A cada issue se le tiene que linkear una branch con la siguiente estructura Clase-NombreDeLaTarea ej. `Admin-plantilla-vistas`.
3. Todos los commit tienen que ser en español.
4. Cada issue debe tener tags.

## Reglas para los controladores

1. Se nombrarán con PascalCase ej. `UserController.php`.
2. No hacer echo en un controlador.
3. Las funciones se deben nombrar con cammelCase ej.
   ```php
   public function updateToy(string $id){}
   ```
4. Los parametros deben tener el tipo ej. 
   ```php
   public function update(string $id){}
   ```
5. Las funciones deben tener tipo de retorno ej.
   ```php
   public function update(string $id): View {}
   ```
6. Si se mandará algo a la vista, debe ser medio por `$viewData` que es un arreglo, a no ser de que sean datos en sesión (alertas).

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