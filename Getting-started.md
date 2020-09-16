# Requirements
* PHP 7.3 or newer
* Database server (By default there is a MySQL database connection setup in ```Framework/Database/MySQL.php``` but this can be customized)
* Web server (support for apache is pre-supplied, for nginx a custom setup is needed)

# Getting started

***

## Creating your first route:
Go to the `public/index.php` file. Then above this line of code "`Route::run`" add your first route with the following code:
```php
Route::get('/home', function () {echo 'Hello World!'});
```
If you navigate to the `/home` URL in your browser you will see a nice welcom message: "Hello World!".

Routes may also call a method inside a class. Here is an example:
```php
Route::get('/home', [App\Controllers\TestController::class, 'index']);
```
In this case the `index()` method on the `TestController` class will be called. Check out the [Controller]() part of getting started for more info.

**Click [here]() for more info on Routes**

***

## Working with views
Let's navigate to the `Views` folder. Here you will see 3 folders: `Components`, `Layouts` and `Pages`. For this example we will use the default layout file and create a custom page file. Go to the `Views/Pages` and create a new file called: `example.page.php`.

Then in the Controller method or in the route function we can display our new view with the following line of code:
```php
return Pages::view('default', 'example', ['title' => 'This is an example page']);
```

**Click [here]() for more info on Views**

***

#





