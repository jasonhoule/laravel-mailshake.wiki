* [Close](#close)
* [Create](#create)
* [Get](#get)
* [Ignore](#ignore)
* [List](#list)
* [Reopen](#reopen)

<a name="close"></a>
### Close
Marks a lead as "Won" (or "Lost" if you send in that status). The alternative to these 
states is "Ignored" which means that the lead wasn't worth pursuing.
```php
Leads::close(int $campaignID = null, string $emailAddress = null, int $recipientID = null, int $leadID = null, string $status = null) : bool
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | No | If _emailAddress_ is passed without _campaignID_, the latest campaign will be used. |
| emailAddress | | No | The email address of a recipient in this campaign. |
| recipientID | | No | The ID of the recipient that this lead refers to. |
| leadID | | No | The ID of the lead. |
| status | closed | No | Can be set to _closed_ or _lost_. |

#### Return Value
Return true if successful.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="create"></a>
### Create
Creates one or more leads from recipients of a campaign. You can either pass in the IDs of 
recipients or if it's easier, you can pass their email address instead. If a recipient was 
already a lead and was won, this will reopen them as a lead. 
```php
Leads::create(int $campaignID = null, array $emailAddresses = null, int $recipientIDs
```

#### Parameters
| Parameter | Default | Required | Description | 
| --- | --- | :---: | --- |
| campaignID | | No | The ID of the campaign from which to create a lead.  If _emailAddresses_ is passed without _campaignID_, the latest campaign will be used.|
| emailAddresses | | No | An array of email addresses to find recipients from for creating leads. this list will be added to _recipientIDs_ parameter if both are passed. |
| recipientIDs | | No | A list of recipient IDs to create leads from. |
 
#### Return Value
Returns a [CreatedLeads](https://github.com/jasonhoule/laravel-mailshake/wiki/CreatedLeads) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="get"></a>
### Get
Gets a single lead. A [NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound) 
exception will be thrown if the lead could not be found.
```php
Leads::get(int $leadID = null, int $recipientID = null, int $campaignID = null, string $emailAddress = null) : Lead
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| leadID | | Yes* | The ID of a lead |
| recipientID | | Yes* | The ID of the recipient that this lead is for. |
| campaignID | | Yes* | The campaign that this recipient belongs to. Required if _emailAddress_ is specified. |
| emailAddress | | Yes* | The email address of the recipient. |
\* Either _leadID_, _recipientID_, or _emailAddress_ is required.

#### Return Value
Returns a [Lead](https://github.com/jasonhoule/laravel-mailshake/wiki/Lead) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="ignore"></a>
### Ignore
Marks a lead as "ignored" which means the lead was not worth pursuing. Use 
[Close](#close) and pass lost as the status to indicate you worked on this lead but 
it didn't pan out.
```php
Leads::ignore(int $campaignID = null, string $emailAddress = null, int $recipientID = null, int $leadID = null ) : LeadStatus
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | No | If _emailAddress_ is passed without _campaignID_ the latest campaign will be used. |
| emailAddress | | No | The email address of a recipient in this campaign. |
| recipientID | | No | The ID of the recipient that this lead refers to. |
| leadID | | No | The ID of the lead. |

#### Return Value
Returns a [LeadStatus](https://github.com/jasonhoule/laravel-mailshake/wiki/LeadStatus) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="list"></a>
### List
Lists your leads. You can use this to search leads, filter by status, or find leads 
assigned to a member of the team.
```php
Leads::list(int $campaignID = null, string $status = null, string $assignedToEmailAddress = null, string $search = null, string $nextToken = null, int $perPage = 100) : Collection
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | No | Filter leads to the ones from this campaign. |
| status | | No | Filter to leads in a particular status. _open_, _ignored_, _closed_, _lost_ |
| assignedToEmailAddress | | No | Leads assigned to a member of the team. |
| search | | No | A search term to filter leads against. |
| nextToken | | No | Fetches the next page from a previous request. |
| perPage | 100 | No | How many results to get at once, up to 100. |

#### Return Value
Returns a Collection of [Lead](https://github.com/jasonhoule/laravel-mailshake/wiki/Lead) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="reopen"></a>
### Reopen
Takes a closed or ignored lead and makes it open again and available for review.
```php
Leads::reopen(int $campaignID = null, string $emailAddress = null, int $recipientID = null, int $leadID = null) : LeadStatus
```

##### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | No | If _emailAddress_ is passed without _campaignID_ the latest campaign will be used. |
| emailAddress | | No | The email address of a recipient in this campaign. |
| recipientID | | No | The ID of the recipient that this lead refers to. |
| leadID | | No | The ID of the lead. |

#### Return Value
Returns a [LeadStatus](https://github.com/jasonhoule/laravel-mailshake/wiki/LeadStatus) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.
