* [List Members](#list-members)

### List Members
List the users belonging to this team.

```php
Team::listMembers(string $search = null, string $nextToken = null, int $perPage = 100) : Collection
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| search | | No | Filters the returned users |
| nextToken | | No | Fetches the next page from a previous request |
| perPage | 100 | No | How many results to get at once, up to 100. |

#### Return Value
Returns a Collection of [User](https://github.com/jasonhoule/laravel-mailshake/wiki/User) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.
