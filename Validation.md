## Validating data

Validation logic is build in and can be used for validating data inpup (including files). The `Request` object can be used as first parameter type to get all the data from the request in the parameter. Check the following code:

```php
public function registerUser(Request $request)
{
    $validation = new Validation(
        $request->body, // contains array of data
        [
            // array with all the fields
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
        ]);
}
```

## Validation errors

Validation errors can be accessed with the validationErrors variable within the object. Check the following code:

```php
if (count($validation->validationErrors) > 0) {
    // your error handling here
}
```

## All validation methods

|Methods|Functionality|
|---|---|
|required|Checks if input exists and is filled|
|email|Checks if input is a valid email address|
|string|Checks if input is of type string|
|integer|Checks if input is of type integer|
|confirmation|Checks if input with `_confirmation` behind same name has same value|
|boolean:`strict`|Checks if input is of type boolean|
|array|Checks if input is of type array|
|active_url|Checks if input is a active url|
|after:`data`|Checks if input is after specified date|
|date|Checks if input is of type date|
|different:`value`|Checks if input is different as specified value|
|ipaddress|Checks if value is a valid ipaddress|
|json|Checks if input is valid JSON|
|length:`length`|Checks if input is same as specified length|
|unique:`database table`|Checks if input is unique in database table (column is the name of field)|
|phone|Checks if input is a valid phone number|
|exists:`database table`|Checks if table exists in database table (column is the name of field)|
|image|Checks if file is of type image|
|size:`max size`|Checks if size of file does not exeed specified value|
|file|Check if file really is a file|

