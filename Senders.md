* [List](#list)

### List
List all of a team's senders

```php
Senders:list(string $search = null, string $nextToken = null, int $perPage = 100) : Collection
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| search | | No | Filters what senders are returned |
| nextToken | | No | Fetches the next page from a previous request. |
| perPage | 100 | No | How many results to get at once, limit 100. |

#### Return Value
Returns a Collection of [Sender](https://github.com/jasonhoule/laravel-mailshake/wiki/Sender) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.
