* [Create](#create)
* [Delete](#delete)

### Create
Starts a subscription for a type of push.
```php
Push::create(string $targetUrl, string $event, array $filter = null) : int
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| targetUrl | | Yes | The publicly accessible url to your servers that we should send a POST request to. We highly recommend using https and including a secret key so that other actors can’t send requests as if they were Mailshake. |
| event | | Yes | The type of [event](#event) you are subscribing to. |
| filter | | No | If you only want subscriptions when certain criteria are met ([filters](#filters)), specify them as a JSON object. |

<a name="event"></a>
##### Event
| Event | Description |
| --- | --- |
| Clicked | Someone clicked a link. |
| Opened | Someone opened an email. |
| Replied | Someone replied to one of your emails. |
| MessageSent | Mailshake sent an email on your behalf. |
| LeadStatusChanged | A leads status was changed. |

<a name="filters"></a>
##### Filters
You can apply a filter to some events so that you only get pushes that meet certain criteria:

| Field | Description |
| --- | --- |
| campaignID | To only get events for a specific campaign. |
| campaignMessageID | For events based on message, only get events for a specific message. |
| excludeDuplicates | _true_ if you do not want to get pushes for duplicate opens or clicks. |
| matchUrl | For clicks you can only be notified when the exact url is clicked. |
| messageType | For sent messages you can be notified only when certain types of messages are sent. _one-off_, _campaign_ |

#### Return Value
Returns an int representing the ID of the created push request.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.

<a name="delete"></a>
### Delete
Unsubscribe from a push that you previously created. Since all subscribed pushes 
require a unique _targetUrl_ that is all you need to send to delete your push.
```php
Push::delete(string $targetUrl) : bool
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| targetUrl | | Yes | The unique target URL of a push. |

#### Return Value
Returns _true_ if the push has been deleted.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.
