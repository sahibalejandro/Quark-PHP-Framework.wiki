Controllers are simple classes with methods that responds to requested URLs (routes) in your application.  
Let's say you want to respond to the following URL on your site: `example.com/users/create`, then you need a `UsersController` with a `create` method, as following:

```php
class UsersController extends QuarkController
{
    public function create()
    {
        echo 'Hello World';
    }
}
```