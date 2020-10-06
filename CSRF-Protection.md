Cross-site request forgery is a vulnerability that allows atackers to send requests to your backend as an authenticated user. To prevent this the framework has a token that is stored in a cookie. This token also needs to be send whenever a post, put or delete request is done. Then in the backend the framework will check if the 2 tokens match, if they do the request will go through. 

## Post, put and delete requests

Whenever you have a form in your view that posts data you will need to add a hidden input with the name `CSRFtoken`. This input needs to contain the same token as is found inside the cookie. Here is an example:

```php
<form action="/endpoint" method="post">
    <input type="hidden" name="CSRFtoken" value="<?php echo $_COOKIE['CSRFToken']; ?>" />
    ...
</form>
```

**It is recommended to create a component for this so you can just put  a `{{ @include(CSRF) }}` tag where needed. Read more about it [here](https://github.com/rubex01/framework-rubex/wiki/Views)**

## Javascript requests

When doing javascript requests, the csrf token is also needed. You just include it the same way as with the form. The name of the form data or json object will need to be CSRFtoken and it will need to include the same token as in the cookie.

## Disabling CSRF protection

If really need to disable the protection against CSRF attacks you can do so by chaining the `disableCSRF()` method after your route like this:

```php
Route::post('/', [App\Controllers\ExampleController::class, 'index'])->disableCSRF();
```