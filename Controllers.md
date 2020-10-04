Instead of handling stuff you want the application to do in the `Web/Routes.php` file you can use `Controllers` to handle all this logic. A route can point to a `method` within the `controller`. This `method` will run on a request to the route.

## Creating a controller

We create a controller using the following command: `php Framework/Commands/Run.php` choose `Create` choose `controller`. Now the framework will generate a controller for you. It will look like this:

```php
namespace App\Controllers;

class test
{
    public function index()
    {
        // some code
    }
}
```

## Pointing a route to a controller method

You can point a route to a controller method like this:

```php
Route::get('/', [App\Controllers\ExampleController::class, 'index']);
```

This means the `index()` method of the `ExampleController` will be called on a request to that route.

## Returning pages in the controller

A lot of the time you want to return a html page to a user when they send a request. This can be done in the controller using the `Pages` class. You can also give data to the html page you want to display. Check out the following controller method:

```php
public function getAccountPage()
    {
        return Pages::view('default', 'account', [
                'title' => 'Your account',
                'user' => Auth::$user
        ], false);
    }
```

This method will return the `account` page in the `Views/pages` folder and uses the `default` layout that is found in the `Views/Layout` folder. In the page you can access the data like this:

```php
<div>
    <h1><?php echo $data['title'] ?></h1>
    <ul>
        <?php foreach($data['user'] as $userInfoItem) { ?>
            <li><?php echo htmlspecialchars($userInfoItem); ?></li>
        <?php } ?>
    </ul>
</div>
```

**More info on Pagees here: [Pages](/)**

## Getting request information

Sometimes you need request information, think of a post route that posts data. If this points to a `method` in your controller you will need to catch the data ofcourse. This is done with the `Request` object. Give this as the first parameter and the framework will give the variable all the request information you need. Check it out:

```php
public function registerUser(Request $request)
{
    $username = $request->input('username'); // just retreive one field
    $body = $request->body; // all post data
    $headers = $request->headers; // all request headers
    $all = $request->all(); // all the data that is available
    $requestMethod = $request->requestMethod() // request method
}
```

**More info on Requests here: [Requests](/)**
