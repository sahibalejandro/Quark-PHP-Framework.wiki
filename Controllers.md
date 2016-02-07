Controllers are simple classes with methods that responds to requested URLs (routes) in your application.  
Let's say you want to respond to the following URL on your site: `example.com/users/create`, then you need a `UsersController` with a `create` method, as following:

```php
class UsersController extends QuarkController
{
    public function create()
    {
        // Show form to create a user...
    }
}
```

Parameters in the URL are passed automatically to your controller's methods, for example, the URL for a user to edit their profile can be `example.com/users/edit/123`, then in your method:

```php
class UsersController extends QuarkController
{
    public function edit($userId)
    {
        // $userId is 123
    }
}
```