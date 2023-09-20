## Funcionalidad interesante 1

**Carrito de compras**

Esta funcionalidad consiste principalmente en la implementación del carrito de compras, una sección donde el usuario puede ir añadiendo los juguetes y técnicas que desee comprar, para finalmente, en esa misma sección, realizar la compra como tal de todo lo añadido.

Su implementación se encuentra en los siguientes archivos, en las líneas ahí mismo indicadas:
* CartController.php: líneas 1 - 114.
* cart/index.blade.php: líneas 1 - 78.
* web.php: líneas 58 - 65.

## Funcionalidad interesante 2

**Search toys y search techniques**

Esta funcionalidad consiste en posiblitar la búsqueda de toys y techniques (en sus respectivas vistas) a partir de palabras clave en su nombre.

Su implementación se encuentra en los siguientes archivos, en las líneas ahí mismo indicadas:
* ToyController.php: líneas 55 - 87.
* TechniqueController.php: líneas 49 - 81.
* toy/results.blade.php: líneas 1 - 53.
* technique/results.blade.php: líneas 1 - 46.
* web.php: líneas 29, 30, 53, 54.

## Funcionalidad interesante 3

**Top juguetes más vendidos**

Esta funcionalidad consiste en la visualización a partir de una tabla comparativa ordenada de mayor a menor, cuál es el orden de los juguetes más vendidos, indicando su nombre/modelo y su cantidad total vendida históricamente, de forma respectiva.

Su implementación se encuentra en los siguientes archivos, en las líneas ahí mismo indicadas:
* ToyController.php: líneas 20 - 32.
* toy/index.blade.php: líneas 62 - 84.

## Funcionalidad interesante 4

**Top técnicas más calificadas**

Esta funcionalidad consiste en la visualización a partir de una tabla comparativa ordenada de mayor a menor, cuál es el orden de las técnicas más comentadas (reviews), indicando su nombre/modelo y la cantidad total de veces que se ha comentado históricamente, de forma respectiva.

Su implementación se encuentra en los siguientes archivos, en las líneas ahí mismo indicadas:
* TechniqueController.php: líneas 14, 18, 21 - 26.
* technique/index.blade.php: líneas 38 - 58.
