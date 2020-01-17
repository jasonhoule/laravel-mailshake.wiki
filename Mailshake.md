* [Me](#me)

### Me
You can use this to test that your configuration is working correctly. It will return 
information about the current user you are authenticating as.
```php
Mailshake::me()
```

#### Return Value
Returns a [User](https://github.com/jasonhoule/laravel-mailshake/wiki/User) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.
