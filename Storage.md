## Saving files

Saving files in the framework is very easy. There is a possibility to store files publicly and privately. Let's take a look at the code:

```php
public function uploadAvatar(Request $request)
{
    $upload = Storage::upload($request->input('avatar'), true, 'profile/avatars/', false);
                // Parameters: $file, bool $public, string $dir = null, bool $overwrite = false, string $customName = null
}
```

In this case the file avatar will be uploaded to the public directory with a subdirectory of `profile/avatars` and wont overwrite if there is an existing file. In this case the last parameter is not given so the file will get a random generated name.

The upload variable will look like this after the upload (public storage):

```
Array
(
    [location] => E:\xampp\htdocs\Framework\Storage/../../public/assets/storage/profile/avatars/xpgIhSDWfc2af90d0403f60f51198358bad6380120201007082252.png
    [browserLocation] => /assets/storage/profile/avatars/xpgIhSDWfc2af90d0403f60f51198358bad6380120201007082252.png
    [cleanLocation] => /public/assets/storage/profile/avatars/xpgIhSDWfc2af90d0403f60f51198358bad6380120201007082252.png
    [fileName] => xpgIhSDWfc2af90d0403f60f51198358bad6380120201007082252.png
    [fileExtension] => png
    [fileType] => image/png
)
```

And like this if it is stored privately:

```
Array
(
    [location] => E:\xampp\htdocs\Framework\Storage/../../Storage/App/profile/avatars/umOGaoam3ca2e6ed1c387a94fdcdace9ec3372e520201007082349.png
    [browserLocation] => Unreadable from browser, because this is not stored in public storage.
    [cleanLocation] => Storage/App/profile/avatars/umOGaoam3ca2e6ed1c387a94fdcdace9ec3372e520201007082349.png
    [fileName] => umOGaoam3ca2e6ed1c387a94fdcdace9ec3372e520201007082349.png
    [fileExtension] => png
    [fileType] => image/png
)
```

## Deleting files

Deleting files can be done by using the `delete` method. The only parameter will be the path. Here is an example:

```php
Storage::delete('E:\xampp\htdocs\Framework\Storage/../../Storage/App/profile/avatars/umOGaoam3ca2e6ed1c387a94fdcdace9ec3372e520201007082349.png');
```