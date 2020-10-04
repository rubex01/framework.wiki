## To generate a middleware use the command: php Framework/Commands/Run.php and choose Create then choose middleware.

The middleware will always execute before the route functions are ran. The framework already includes a middleware that does an authentication check.

### Creating a middleware:

A middleware class should be in the `App/Middleware` directory. The middleware class will require 2 specific methods to function: the `handle()` and `onFailure()` method. The `handle()` method needs to return a boolean. The `onFailure()` method is called when the `handle()` method returns false.

To generate a middleware use the command: `php Framework/Commands/Run.php` and choose `Create` then choose `middleware`.

Here is an example of a middleware function that checks a users age:

```php
namespace App\Middleware;

use Framework\Auth\Auth;

class ageCheck
{
    public function handle()
    {
        if (Auth::$user['age'] >= 18) {
            return true;
        }
        return false;
    }

    public function onFailure()
    {
        echo 'You are not old enough';
    }
}
```

### Declaring the middleware:

To use the middleware, we first need to declare it in the `App/Config.php` file. In this file you will see an array: `$routeMiddleware`. Add your middleware here. Choose a name and use it as a key in the array, then as value you will give it the class of your middleware:

```php
// (...)

public static $routeMiddleware = [
    'auth' => \App\Middleware\Authentication::class,
    'ageCheck' => \App\Middleware\AgeCheck::class, // your new middleware
];

// (...)
```

### Adding the middleware to a route:

```php
Route::get('/buy-alcohol/(.*)', [App\Controllers\ProductController::class, 'buyProduct'])->middleware(['ageCheck']);
```








