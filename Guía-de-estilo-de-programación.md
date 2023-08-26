## Laravel Pint

Para usar Laravel Pint en el proyecto basta con usar este comando en la consola

```
./vendor/bin/pint
```

## Blade

### Acceso a campos de $viewData

Se debe usar la comilla simple

```php
$viewData['title']
```

### if/else

Para el if y el else se debe identar así

```blade
    @if (session('success'))
        <div class="alert alert-success" role="alert"> 
            {{ session('success') }}
        </div>
    @elseif (session('deleted'))
        <div class="alert alert-danger" role="alert">
            {{ session('deleted') }}
        </div>
    @endif
```

### foreach

El foreach se debe identar así

````blade
@foreach ()
    <div>
        <p>Lorem ipsum</p>
    </div>
@endforeach
```