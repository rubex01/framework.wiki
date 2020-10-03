# Requirements
* PHP 7.3 or newer
* get_browser PHP extension enabled (only if you want to use the auhtentication features)
* A database
* Web server

# Getting started

***

If you start the project for the first time you will need to generate an ENV file. Do this by typing the following command in your terminal: `php Framework/Commands/Run.php`, it will see you are there for the first time and ask if you want the framework to make everything working.

***

## Creating your first route:
Go to the `Web/Routes.php` file. Create your first route with the following code:
```php
Route::get('/home', function () {echo 'Hello World!'});
```
If you navigate to the `/home` URL in your browser you will see a nice welcome message: "Hello World!".

Routes may also call a method inside a class. Here is an example:
```php
Route::get('/home', [App\Controllers\TestController::class, 'index']);
```
In this case the `index()` method on the `TestController` class wich is located in `App/Controllers` will be called. Check out the [Documentation](https://framework-rubex.readthedocs.io/en/latest/) for more information on Controllers.

**Click [here](https://framework-rubex.readthedocs.io/en/latest/) for more info on Routes**

***

## Working with views
Let's navigate to the `Views` folder. Here you will see 3 folders: `Components`, `Layouts` and `Pages`. For this example we will use the default layout file and create a custom page file. Go to the `Views/Pages` and create a new file called: `example.page.php`.

Then in the Controller method or in the route function we can display our new view with the following line of code:
```php
return Pages::view('default', 'example', ['title' => 'This is an example page']);
````

### The components folder
The component folder is meant for holding small HTML components that . Think of a contact form, navigation bar or a Login form. These items are standalone HTML Components that are meant to be included in pages or layouts.
**A simple head component that holds the default assets of every page:**
```HTML
<title><?php echo $data['title']; ?></title>
<link rel="stylesheet" href="/assets/css/app.css">
```

### The layout folder
The layout folder is meant for holding default layouts for pages. We can use a layout for the pages that display a product of the webshop. The layout of the page will be the same in a lot of cases.

**A simple page that holds some custom variables and that is used by the default layout:**
```PHP
<html>

<head>
    <?php include __DIR__ . '/../Components/head.component.php'; ?>
</head>

<body>

    <?php include_once $page; ?>

</body>

</html>
```

### The pages folder
The pages folder is meant for holding pages. If we want to have a login page we would create a new file in the Pages folder and add a login form component from the components folder. We can also use specified data here, if we want to display a username for example we can give it to the page with the controller.

**A simple default layout that includes the page and a component for including the assets:**
```PHP
<div class="container">
    <div class="block">
        <div class="block-subtitle">
            <h4 class="block-subtitle-text"><?php echo htmlspecialchars($data['subheader']); ?></h4>
        </div>
        <div class="block-title">
            <h1 class="block-title-text"><?php echo $data['header']; ?></h1>
        </div>
        <div class="block-action">
            <a href="/test" type="button" role="button" class="block-action-button">See the documentation</a>
        </div>
    </div>
</div>
```

**Click [here](https://framework-rubex.readthedocs.io/en/latest/) for more info on Views**

***

## Creating a migration
Migrations can be found in the `Migrations` folder of the root of the project.

By default there are already 2 migrations containing user tables to manage Authentication within the framework. You can customize and delete these if you want a custom authentication or don't need it. _If you delete these you will need to change the authentication variable in `App/Config.php` to false_

Migrations are created with the following command: `php Framework/Commands/Run.php` and choose `Create` Then it will ask what type of file you want to generate. Choose `migration` and fill in the name you want to use. 

After opening your newly created migration you can add an SQL script that will create and drop the table and fields within the table.

## Running migrations
To run migrations we will need to run the following command: `php Framework/Commands/Run.php` and choose `RunMigrations`. It will ask you to fill in a method: up or down. Up will execute the SQL commands in the "up" method of the migration and "down" the down method. 

**Click [here](https://framework-rubex.readthedocs.io/en/latest/) for more info on Migrations**

***

## Using authentication
The framework has default auhtentication logic build in. To disable this, go to `App/Config.php` and change the authentication variable to `false`. However, the login and logout endpoints are not configured. You will need to create these yourself! Here are some basic functions the Authentication class provides:

```php
Auth::check() // Will return true or false depending on user login status.

Auth::login(array $user) // Will log the user in if the correct values are given: ['email' => 'email', 'password' => 'password'].

Auth::logout() // Will log the user out, and remove the session from database.

Auth::logoutOtherDevices(string $password) // Will logout all other sessions except current one (password needed).
```

The register functionality is not included by default and you will need to create this yourself. The framework expects the passwords to be saved in BCRYPT so keep that in mind.

**Click [here](https://framework-rubex.readthedocs.io/en/latest/) for more info on Authentication**

***

## Validating input
There is build in validation input (even for files). To use this we need to set our first parameter of a method to this: `Request $request`. Lets check out a code example:

```php
$validation = new Validation(
    $request->body, // Contains all the data that is contained in the body of the request
    [
        // Contains all the fields
        'avatar' => ['file', 'image', 'size:500000'],
        'email' => ['required', 'email', 'unique:users'],
        'password' => ['required', 'string'],
    ],
    [
        // Contains all the custom messages for validation errors
        'avatar.file' => 'Avatar is not a file',
        'avatar.image' => 'Avatar doesn't contain a valid image',
        'avatar.size:500000' => 'Avatar is to large',
        'email.required' => 'Email is required',
        'email.email' => 'Please use a valid email address',
        'email.unique:users' => 'There is already an account with this email address',
        'password.required' => 'Password is required',
    ]
);

// If there are validation errors
if (count($validation->validationErrors) > 0) {
    die();
}
```

Validation errors can be accessed by `$validation->validationErrors`. This will return an array with all the details about the errors. 

**Click [here](https://framework-rubex.readthedocs.io/en/latest/) for more info on Validation**

***

## Using roles
As you might know there is a default migration with the users table included. This table contains a column named role but by default the role logic is not enabled. To generate a role file, run the following command: ` php Framework/Commands/Run.php` and choose `EnableRoles`. This command will generate a Roles.json file in the root of your project. It will look like the following:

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
The role column in your database will need to include a role that is also given in the roles array in the JSON object. This means both "super_admin" and "admin" can execute the `ADMIN_PANEL` action. These actions can be applied to individual routes, check out the following code:

```php
Route::get('/', [App\Controllers\PagesController::class, 'adminPanel'])->action('ADMIN_PANEL');
```

Now only people with the roles displayed in the array under the action `ADMIN_PANEL` will be able to access this route. 

Note that this is only supposed to be used for simple role checking. More complex checking might still require middleware.

**Click [here](https://framework-rubex.readthedocs.io/en/latest/) for more info on Roles**

***

## Using the Storage controller
Managing files is very easy. Once you upload a file and submit the form you can upload the file to your specified location with the following code:

```php
public function upload(Request $request)
{
    $upload = Storage::upload($request->input('avatar'), true, 'profile/avatars/', false);
}
```

This will return an array with information about the file you just uploaded to the storage. You can also delete a file really easy by using the following code:

```php
$delete = Storage::delete(__DIR__.'/Storage/App/image.png');
```

**Click [here](https://framework-rubex.readthedocs.io/en/latest/) for more info on Storage**

***
