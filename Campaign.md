* [Create](#create)
* [Export](#export)
* [Export Status](#export-status)
* [Get](#get)
* [List](#list)
* [Pause](#pause)
* [Unpause](#unpause)

<a name="create"></a>
### Create
Creates a new campaign. This campaign cannot be sent until the user finishes the 
wizard in Mailshake's user interface but you can add recipients.
```php
Campaign::create(string $title = null, string $senderID = null) : Campaign
```

#### Parameters
| Parameter | Default | Required | Description | 
| --- | --- | :---: | --- |
| title | [Month] [Day] Outreach | No | A title to give to the campaign. |
| senderID | | | No | The id of the sender to use for this campaign. If not specified and the team only has one sender it will be selected automatically. |

#### Return Value
Returns a [Campaign](https://github.com/jasonhoule/laravel-mailshake/wiki/CampaignModel) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="export"></a>
### Export
Asynchronously starts an export of one or more campaigns to CSV format. All campaign 
data will be included in a single csv file you can download.
```php
Campaign::export(int $campaignID, string $exportType, string $timezone = null) : CampaignExportRequest
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | Yes | The campaign ID to export. |
| exportType | | Yes | The type of export to perform. _simple_, _show-each-message_, _unsubscribes_ |
| timezone | UTC | No | The timezone that dates in the export should be based in. |

#### Return Value
Returns a [CampaignExportRequest](https://github.com/jasonhoule/laravel-mailshake/wiki/CampaignExportRequest) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="export-status"></a>
### Export Status
Exporting campaigns is an asynchronous process, so this endpoint lets you check on how 
things are going. If isFinished is true, then the export has completed. The 
csvDownloadUrl field provides the csv file you can download.
```php
Campaign::exportStatus(int $statusID) : CampaignExport
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| statusID | | Yes | The checkStatusID returned in the CampaignExportRequest from the export call. |

#### Return Value
Returns a [CampaignExport](https://github.com/jasonhoule/laravel-mailshake/wiki/CampaignExport) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="get"></a>
### Get
Retrieves a single campaign and it's message sequence. A NotFound exception will be 
thrown if the campaign could not be found.
```php
Campaign::get(int $campaignID) : Campaign
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | Yes | The ID of the campaign to retrieve. |

#### Return Value
Returns a [Campaign](https://github.com/jasonhoule/laravel-mailshake/wiki/CampaignModel) object.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="list"></a>
### List
List all of a team's campaigns.
```php
Campaign::list(string $search = null, strint $nextToken = null, int $perPage = null) : Collection
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| search | | No | Filters what campaigns are returned. |
| nextToken | | No | Fetches the next page from a previous request. |
| perPage | 100 | No | How many results to get at once, up to 100. |

#### Return Value
Returns a Collection of [Campaign](https://github.com/jasonhoule/laravel-mailshake/wiki/CampaignModel) objects.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="pause"></a>
### Pause
Immediately pauses all sending for a campaign. If a batch of emails for this campaign 
is currently being sent they will not be stopped.
```php
Campaign::pause(int $campaignID) : bool
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | Yes | The campaign to pause. |

#### Return Value
Returns true if successful.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

<a name="unpause"></a>
### Unpause
Resumes sending for a campaign. This team's sending calendar will reschedule itself 
to account for this campaign's pending emails. In rare cases it may take up to 5 
minutes for the calendar to show scheduled times for this campaign.
```php
Campaign::unpause(int $campaignID) : bool
```

#### Parameters
| Parameter | Default | Required | Description |
| --- | --- | :---: | --- |
| campaignID | | Yes | The campaign to unpause. |

#### Return Value
Returns true if successful.

#### Exceptions
Possible exceptions thrown.

**[InternalError](https://github.com/jasonhoule/laravel-mailshake/wiki/InternalError)** -
Thrown when Mailshake returns a 500 error.

**[NotFound](https://github.com/jasonhoule/laravel-mailshake/wiki/NotFound)** - 
Thrown when Mailshake returns a 404.

