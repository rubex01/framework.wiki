# Requirements
* PHP 7.3 or newer
* Database server (By default there is a MySQL database connection setup in ```Framework/Database/MySQL.php``` but this can be customized)
* Web server (support for apache is pre-supplied, for nginx a custom setup is needed)

# Getting started
## Creating your first route:
Routes are created in the ```index.php``` that is located in the ```public``` folder of the project. To create a new route use the following code:
```php
Route::get('/home', [App\Controllers\TestController::class, 'index']);
```
### Or
```php
Route::get('/home', function () {echo 'Hello World!'});
```
When going to the /home url the index method of the TestController or the given function will be called. Ofcourse HTTP supports multiple methods so we have the possibility to change the ::get method to the following: post, put, patch, delete, options.

If we want to add middleware to the route we can do that by chaining a method after it like so: 
```php
Route::get('/home', [App\Controllers\TestController::class, 'index'])->middleware(['auth']);
```
The middleware function requires an array of strings as parameters. We can specify the class of the middleware in the following config file: ```App/Config.php```. To add a new middleware add a new item to the $routeMiddleware array: ```'age' => \App\Middleware\AgeMiddleware::class,```.

The route will call the middleware before calling the route method or function. The middleware needs to have a handle function that will return a boolean. If the value is true the middleware is passed and the route method or function will be executed.

By default CSRF protection is enabled for all methods that post data. To disable this for a specific route we can chain the disableCSRF method after a route like so:
```php
Route::get('/home', [App\Controllers\TestController::class, 'index'])->disableCSRF();
```