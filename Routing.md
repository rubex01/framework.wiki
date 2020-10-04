## Basics

### Basic route:

The most basic Route contains the path of the url and a function that the Route needs to execute when a request is done to the specified path. Here is an example on how to make a basic Route:

```php
Route::get('/path', function() {
    echo 'Hello world!';
)};
```

### Location of the routes:

Routes are stored in `Web/Routes.php`. If you go there you will find an example route. You can add your own routes in there as well.

### Using controllers with your route:

Controllers can be found in `App/Controllers`. These controllers can be used in the route with the following code:

```php
Route::get('/path', [App\Controllers\ExampleController::class, 'index']);
```

When this route gets requested by a user you the method `index()` will be called in the `App/Controllers/ExampleController` Controller.

**More info on controllers here: [Controllers](https://github.com/rubex01/framework-rubex/wiki/Controllers)**

### Different request methods:

Of course there are many different types of request methods. You need to specify which type of request a route is after the Route:: portion. These are the possibilities:

```php
Route::get($uri, $callback);
Route::post($uri, $callback);
Route::put($uri, $callback);
Route::patch($uri, $callback);
Route::delete($uri, $callback);
Route::options($uri, $callback);
```

### CSRF Protection:

This frameworks has CSRF protection build in by default. It is also enabled by default, this means that on all routes that post data you will need to send an item with the name: `CSRFtoken` which contains the same token as is saved in the cookie called `CSRFToken`.

If you really want to, you can disable CSRF protection for a route by chaining the `disableCSRF` method to a route. Here is an example:

```php
Route::get('/path', [App\Controllers\ExampleController::class, 'index'])->disableCSRF();
```

**More info on CSRF here: [CSRF](https://github.com/rubex01/framework-rubex/wiki/CSRF-Protection)**

## Parameters

### Parameters in a route path:

The framework allows you to put parameters inside a route. Check the following code to see how it works:

```php
Route::get('/product/(.*)', [App\Controllers\ProductController::class, 'getProduct']);
                       ^
                       Contains the `id` of the product in this case
```

In this example this would be a valid path: /product/6. Now in the getProduct method we need to declare a parameter to catch the variable that is given in the url, just like this:

```php
public function getProduct(int $productId)
{
    // Your code...
}
```

Now you can use the productId inside of you getProduct method.

### Parameters without the $_GET super global:

PHP has a super global variable called _GET wich can collect data from a URL. This framework supports the collection method in a different way. By clarifying a Request object as the first parameter of a method we can access the data that would normally be collected in the super global variable.

Imagine we call the following url: /product?product_id=6. Now check how we catch it in the method of our controller:

```php
public function getProduct(Request $request)
{
    $productId = $request->input('product_id');
}
```

If you really want to you can still use the super global _GET.

## Data

### Sending and receiving data:

If a post, put or delete request is done it can, of course, contain data. Lets think of an example, we have a register form that is send to the following endpoint: `/register` which points to the `registerUser` method. To catch the data that is being send to the endpoint we use the Request object. Check the following code:

```php
public function registerUser(Request $request)
{
    $username = $request->input('username'); // will contain only the data where the key is username
    $formData = $request->body; // will contain an array with all the data
}
```

## Middleware

You can connect a middleware to your route. The middleware will always execute before the route functions are ran. For example, it is great for checking if a user is logged in.

### Adding middleware to a route:

Middleware classes are defined in `App/Config.php`. In the array `$routeMiddleware` you will see an example middleware, here you can also add your own middleware. The key is the name of the middleware and the value will contain the class of your middleware.

When you have added a middleware to the `App/Config.php` file you can use it with your route:

```php
Route::get('/my-account', [App\Controllers\UserController::class, 'getMyAccount'])->middleware(['auth']);
```

The `handle()` method in the middleware needs to return a boolean. If the return value is false the `onFailure()` method your middleware class will be called, otherwise, if the return value of the `handle()` method is true the route will go through and execute whatever functionality it is bound to.

**More info on Middleware here: [Middleware](https://github.com/rubex01/framework-rubex/wiki/Middleware)**

## Route groups

Sometimes an application has a lot of endpoints with the same prefix or need to have the same middleware. This can be done by using groups. Every route in a group will contain the groups middleware and prefix. Lets use an account url wich has multiple endpoints as an example:

```php
Route::group(
    [
        'prefix' => '/account',
        'middleware' => ['auth'],
        'routes' => [
            Route::get('/', [App\Controllers\AccountController::class, 'getAccount']),
            Route::put('/update', [App\Controllers\AccountController::class, 'updateAccount']),
            Route::post('/logout', [App\Controllers\AccountController::class, 'logoutUser']),
        ]
    ]
);
```

In this case every route in the group has the prefix `/account` in front of the url and has the middleware `auth` applied to it.

## Roles

The framework supports roles but they are not enabled by default. To begin using roles you need to run this command: `php Framework/Commands/Run.php` and choose `EnableRoles`. This command will generate a Roles.json file in the root of your project. It will look like the following: 

```json
{
    "roles": [
        "super_admin",
        "admin",
        "user"
    ],
    "actions": {
        "ADMIN_PANEL": [
            0,
            1
        ],
        "BLOCK_USER": [
            0,
            1,
            2
        ]
    }
}
```

The role column in your database will need to include a role that is also given in the roles array in the JSON object. 

This setup means both "super_admin" and "admin" can execute the `ADMIN_PANEL` action and every role can execute the `BLOCK_USER` action.

Let's bind an action to a route:

```php
Route::get('/', [App\Controllers\PagesController::class, 'adminPanel'])->action('ADMIN_PANEL');
```

Now only people with the roles displayed in the array under the action ADMIN_PANEL will be able to access this route.

Note that this is only supposed to be used for simple role checking. More complex checking might still require middleware.

**More info on Roles here: [Roles](/)**