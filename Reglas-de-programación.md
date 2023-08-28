## Reglas para el repositorio

### Crear una tarea

1. A cada tarea se ke debe asignar una issue
2. Cada tarea debe tener en la descripción una serie de subtareas que necesitan cumplirse para logar la tarea más grande
3. Cada tarea debe tener una branch asociada, y el nombre de la rama será [NombreDeLaClase]-[Tarea] ej. `Home-plantilla-vistas`

## Reglas para los controladores

1. Siempre empezarán con mayúscula y se nombrarán así: [NombreDeLaClase][Controller].php ej. `UserController.php`
2. No hacer echo en un controlador


## Reglas para los modelos

1. No usar un un setter para el id
2. Definir los atributos de la clase en un comentario de este estilo

   ```php

    /**
     * PRODUCT ATTRIBUTES
     * $this->attributes['id'] - int - contains the product primary key (id)
     * $this->attributes['name'] - string - contains the product name
     * $this->attributes['price'] - int - contains the product price
     * $this->comments - Comment[] - contains the associated comments
     */

   ```

## Reglas para las vistas

1. Todas las vistas que no sean de administrador deben extender del layout app
2. Todas las vistas deben ser de blade
3. No abrir y cerrar etiquetas PHP en las vistas

## Reglas para las rutas

1. Toda ruta debe estar asociada a un controlador
2. No usar funciones en las rutas