* [Add](#add)
* [Add Status](#add-status)
* [Get](#get)
* [List](#list)
* [Pause](#pause)
* [Unpause](#unpause)
* [Unsubscribe](#unsubscribe)

<a name="add"></a>
### Add
Adds new recipients to a campaign. Each campaign can hold up to 5,000 recipients.

If you pass along a full name for your recipients, Mailshake will automatically
prepare first, last, and name (full name) as text replacements. If you only
have a first name, use that value as their full name.

Any other fields you provide (like favorite_color) can be used as text replacements
within your campaign. If a text replacement isn’t found, that recipient’s emails
will not be scheduled until you make corrections.

```php
Recipients::add(int $campaignID, bool $addAsNewList = false, bool $truncateExtraFields = false, string $listOfEmails = null, array $addresses = null, array $csvData) : AddRecipientRequest
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | Yes | The campaign to add these recipients to. |
| addAsNewList | false | No | Pass _true_ to keep these recipients grouped together. Otherwise they will be added to the last list you uploaded to your campaign. |
| truncateExtraFields | false | No | Mailshake limits you to 30 recipient fields. A validation error will reject your request if you go over that limit unless you pass _true_. |
| listOfEmails | | Yes* | A comma or newline separated list of email addresses to add. You can include recipient names by using the format `"John Doe <john@doe.com>"`. |
| addresses | | Yes* | A structured list of recipient data that can include custom fields. |
| csvData | | Yes* | A structured object representing a spreadsheet of comma separated recipient data that can include custom fields. |
\* One is required. _listOfEmails_, _addresses_, _csvData_.

##### Using Addresses
 This option lets you pass in an array of structured data. Each array item should be 
 listed in the following format:
 | Key | Required | Description |
 | emailAddress | Yes | The recipients email address. |
 | fullName | No | The recipients full name or at least first name. |
 | fields | No | An array of key value pairs. Each field can be used as a text replacement. |
 
 ```php
$addresses = [
    [
        'emailAddress' => 'Jason@jasonhoule.com',
        'fullName' => 'Jason Houle',
        'fields' => [
            'website' => 'jasonhoule.com',
            'contact_preference' => 'email',
        ]
    ]
]; 
```

##### Using csvData
Pass in spreadsheet data in comma separated values. You must have a column that 
represents an email address, and optionally a column to represent a full name. All other 
columns will be translated into fields that can be used for text replacement.

| Key | Required | Description |
| --- | --- | --- |
| csvRawData | Yes* | Raw csv data. |
| link | Yes* | A publicly accessible link that hosts recipients email addresses. |
| emailColumnName | Yes | The name of the column that represents recipients email addresses. |
| fullNameColumnName | No | the name of the column that should represent the recipients full name or first name. |
\* Either _csvRawData_ or _link_ is required.

#### Return Value
Adding recipients is an asynchronous process. An [AddRecipientRequest](https://github.com/jasonhoule/laravel-mailshake/wiki/AddRecipientRequest) object will be returned. 
This can be used to check the status of the add request.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.

<a name="add-status"></a>
### Add Status
Adding recipients is an asynchronous process. You can call _addStatus_ to check on the 
process. If the returned _$addRecipients->isFinished_ is true then the import is 
complete. The _$addRecipients->problems_ field will let you determine the exact 
success or failure.

```php
Recipients::addStatus(int $statusID) : AddedRecipients
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| statusID | | Yes | The _checkStatusID_ returned in the AddRecipientRequest during the _Recipients::add_ call. |

#### Return Value
Returns a [AddRecipients](https://github.com/jasonhoule/laravel-mailshake/wiki/AddRecipients) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.

<a name="get"></a>
### Get
Gets a single recipient's basic information. A 
[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)
exception will be thrown if the recipient could not be found.

```php
Recipients::get(int $recipientID = null, int $campaignID = null, string $emailAddress = null ) : Recipient
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| recipientID | | Yes* | The ID of a recipient. |
| campaignID | | No | The campaign that this recipient belongs to. Required if _emailAddress_ is specified. |
| emailAddress | | Yes* | The address of the recipient. |
\* Either _recipientID_ or _emailAddress_ are required.

#### Return Value
Returns a [Recipient](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipient) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.

<a name="list"></a>
### List
Lists all of the recipients in a campaign. You can use this to search recipients, filter 
by activity, or find recipients who have some kind of problem, such as missing fields.

```php
Recipients::list(int $campaignID, RecipientFilterOptions $filter = null, string $search = null, string $nextToken = null, int $perPage = 100) : Collection
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | Yes | The campaign to search. |
| filter | | No | Criteria to filter recipients with. See [RecipientFilterOptions](https://github.com/jasonhoule/laravel-mailshake/wiki/RecipientFilterOptions). |
| search | | No | Search term to filter recipients. |
| nextToken | | No | Fetches the next page from a previous request. |
| perPage | 100 | No | How many results to get at once, up to 100. |

#### Return Value
Returns a Collection containing the nextToken and a Collection of [Recipient](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipient) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.

<a name="pause"></a>
### Pause
Immediately pauses all sending for a single recipient. If any emails for recipient 
are currently being sent they will not be stopped. A 
[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound) exception 
will be thrown if the recipient could not be found.

```php
Recipients::pause(int $campaignID, string $emailAddress) : Recipient
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | Yes | The campaign that this recipient belongs to. |
| emailAddress | | Yes | The address of the recipient. |

#### Return Value
Returns a [Recipient](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipient) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.

<a name="unpause"></a>
### Unpause
Resumes sending for a recipient. The team's sending calendar will reschedule itself 
to account for this recipient's pending emails. In rare cases it may take up to 5 
minutes for the calendar to show updated scheduled times.

A [NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound) exception 
will be thrown if the recipient could not be found or is not paused.

```php
Recipients::unpause(int $campaignID, string $emailAddress) : Recipient
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | Yes | The campaign to unpause. |
| emailAddress | | Yes | The address of the recipient. |

#### Return Value
Returns a [Recipient](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipient) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.

<a name="unsubscribe"></a>
### Unsubscribe
Adds a list of email addresses to your unsubscribe list.

```php
Recipients::unsubscribe(array $emailAddresses) : bool
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| emailAddresses | | Yes | An array of email addresses to unsubscribe. |

#### Return Value
Returns _true_ if successful.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

**[MissingParameter](https://github.com/jasonhoule/laravel-mailshake/wiki/MissingParameter)** -
Thrown when a required parameter is missing.
