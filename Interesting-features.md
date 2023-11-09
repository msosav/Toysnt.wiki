## Interesting functionality 1

**Shopping cart**

This functionality consists mainly in the implementation of the shopping cart, a section where the user can add the toys and techniques he/she wants to buy, to finally, in that same section, make the purchase of everything added.

Its implementation is in the following files, in the lines indicated there:
* CartController.php: lines 1 - 114.
* cart/index.blade.php: lines 1 - 78.
* web.php: lines 58 - 65.

## Interesting functionality 2

**Search toys and search techniques**

This functionality consists in allowing the search of toys and techniques (in their respective views) from keywords in their name.

Its implementation is found in the following files, in the lines indicated there:
* ToyController.php: lines 55 - 87.
* TechniqueController.php: lines 49 - 81.
* toy/results.blade.php: lines 1 - 53.
* technique/results.blade.php: lines 1 - 46.
* web.php: lines 29, 30, 53, 54.

## Interesting functionality 3

**Top best-selling toys**

This functionality consists in visualizing from a comparative table ordered from highest to lowest, what is the order of the most sold toys, indicating their name/model and their total amount sold historically, respectively.

Its implementation can be found in the following files, in the lines indicated there:
* ToyController.php: lines 20 - 32.
* toy/index.blade.php: lines 62 - 84.

## Interesting functionality 4

**Top rated techniques**

This functionality consists of the visualization from a comparative table ordered from highest to lowest, which is the order of the most commented techniques (reviews), indicating its name/model and the total amount of times it has been commented historically, respectively.

Its implementation can be found in the following files, in the lines indicated there:
* TechniqueController.php: lines 14, 18, 21 - 26.
* technique/index.blade.php: lines 38 - 58.
