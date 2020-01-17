# Using Laravel Mailshake

## Activity

* [Clicks](#clicks)
* [Created Leads](#created-leads)
* [Lead Status Changes](#lead-status-changes)
* [Opens](#opens)
* [Replies](#replies)
* [Sent](#sent)

<a name="clicks"></a>
### Clicks
Obtains the most recent links that have been clicked.
```php
clicks(int $campaignID = null, bool $excludeDuplicates, bool $matchUrl = null, string $recipientEmailAddress, string $nextToken, int $perPage = 100) : Collection
```
#### Parameters
| Parameter | Default | Required | Description |
|---|---|:---:|---|
| campaignID | | No | Restrict results to a single campaign. |
| excludedDuplicates | | No | If true this will only not return data when recipients click the same link more than once. |
| matchUrl | | No | An exact matching of a specific link you are tracking. |
| recipientEmailAddress | | No | Limit to specific recipients. If the value passed is not in the format of an email address, a fuzzy search will be done. Passing in firmxyz.com will match anyone on that domain. |
| nextToken | | No | The token used for fetching the next page from a previous request. |
| perPage | 100 | No | The number of results to get per request. Max 100.|

#### Return Values
Returns a collection of [Click](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/model/Click) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/exceptions/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/exception/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="created-leads"></a>
### Created Leads
Obtains the most recently created leads. Usually leads are automatically created from 
the rules you've set up in the lead catcher, but Mailshake users can also manually turn 
recipients into leads.
```php
createdLeads(int $campaignID = null, string $recipientEmailAddress = null, string $assignedToEmailAddress = null, string $nextToken = null, int $perPage = 100) : Collection
```
#### Parameters
| Parameter | Default | Required | Description |
|-----------|---------|:--------:|-------------|
| campaignID | | No | Restrict results to a single campaign. |
| recipientEmailAddress | | No | Limit to specific recipients. If the value passed is not in the format of an email address, a fuzzy search will be done. Ergo, sending in firmxyz.com will match anyone on that domain. |
| assignedToEmailAddress | | No | Only get leads that are assigned to this person on your team. |
| nextToken | | No | Fetches the next page from a previous request. |

#### Return Values
Returns a collection of [Lead](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/model/Lead) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/exceptions/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/exception/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="lead-status-changes"></a>
### Lead Status Changes
Obtains the most recently updated leads. A lead can be closed, ignored, opened, or 
reopened. A reopened lead has open as its status, it's just that at one point that 
lead had been ignored or closed.
```php
leadStatusChanges(int $campaignID = null, string $recipientEmailAddress = null, string $assignedToEmailAddress = null, string $nextToken = null, int $perPage = 100) : Collection 
```

#### Parameters
| Parameter | Default | Required | Description |
|---|---|:---:|---|
| campaignID | | No | Restrict to a single campaign. |
| recipientEmailAddress | | No |  Limit to specific recipients. If the value passed is not in the format of an email address, a fuzzy search will be done. Ergo, sending in firmxyz.com will match anyone on that domain. |
| assignedToEmailAddress | | No | Only get leads that are assigned to this person on your team. |
| nextToken | | No | Fetches the next page from a previous request. |
| perPage | 100 | No | How many results to get at once, up to 100.

#### Return Value
Returns a collection of [Lead](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/model/Lead) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/exceptions/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/exception/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="opens"></a>
### Opens
Obtains the most recent emails opened.
```php
opens(int $campaignID = null, int $campaignMessageID = null, bool $excludeDuplicates = false, string $recipientEmailAddress = null, string $nextToken, int $perPage = 100) : Collection
```

#### Parameters
| Parameter | Default | Required | Description |
|---|---|:---:|---|
| campaignID | | No | Restrict to a single campaign. |
| campaignMessageID | | No | Restrict to a single message within a campaign. |
| excludeDuplicates | false | No | If true this will only not return data when recipients open the same email more than once. |
| recipientEmailAddress | | No | Limit to specific recipients. If the value passed is not in the format of an email address, a fuzzy search will be done. Ergo, sending in firmxyz.com will match anyone on that domain. |
| nextToken | | No | Fetches the next page from a previous request. |
| perPage | 100 | No | How many results to get at once, up to 100. |

#### Return Value
Returns a collection of [Open](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/model/Open) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/exceptions/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/exception/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="replies"></a>
### Replies
Obtains the most recent replies to your sent emails. Pay special attention to replyType 
because you can use this endpoint to look at bounces, out-of-office replies, etc.
```php
replies(string $replyType = null, int $campaignID = null, string $recipientEmailAddress = null, string $nextToken, int $perPage = 100) : Collection
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| replyType | any | No | Filter to only _reply_, _bounce_, _out-of-office_, _unsubscribe_, or _delay-notification_ replies.
| campaignID | | No | Restrict to a single campaign. |
| recipientEmailAddress | | No | Limit to specific recipients. If the value passed is not in the format of an email address, a fuzzy search will be done. Ergo, sending in firmxyz.com will match anyone on that domain. |
| nextToken | | No | Fetches the next page from a previous request. |
| perPage | 100 | No | How many results to get at once, up to 100. |

#### Return Values
Returns a collection of [Reply](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/model/Reply) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/exceptions/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/exception/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="sent"></a>
### Sent
Obtains the most recent emails you have sent. In most cases you'll want to look at 
campaign-based emails, but this endpoint also lets you get one-off replies you've 
sent within Mailshake via Lead Catcher.
```php
sent(string $messageType = null, string $campaignMessageType = null, int $campaignID = null, int $campaignMessageID = null, string $recipientEmailAdress = null, string $nextToken, int $perPage = 100) : Collection
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| messageType | any | No | If specified, you can filter to only _one-off_ or _campaign_ messages. _one-off_ messages are replies you send manually within Mailshake, so in most cases you’ll want to omit this parameter or use _campaign_. |
| campaignMessageType | any | No | Filter to a specific type of message within a campaign. _initial_, _follow-up_, _drip_, _on-click_ |
| campaignID | | No | Restrict to a single campaign. |
| campaignMessageID | | No | Restrict to a single message within a campaign. |
|recipientEmailAddress | | No | Limit to specific recipients. If the value passed is not in the format of an email address, a fuzzy search will be done. Ergo, sending in firmxyz.com will match anyone on that domain. |
| nextToken | | No | Fetches the next page from a previous request. |
| perPage | 100 | No | How many results to get at once, up to 100. |

#### Return Value
Returns a collection of [Sent](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/model/Sent) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/exceptions/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/usage/exception/NotFound)** - 
Thrown when Mailshake returns a 404.
