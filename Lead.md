### Jhoule\Mailshake\Models\Lead

#### Properties
| Property | Type | Description |
| --- | --- | --- |
| id | int | A unique identifier. |
| created | timestamp | The date and time the lead was created. |
| openDate | timestamp | The date and time the lead was marked open. |
| lastStatusChangeDate | timestamp | The date and time that the status last changed. |
| recipient | [Recipient](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipient) | An object representing the recipient of this lead. |
| campaign | [Campaign](https://github.com/jasonhoule/laravel-mailshake/wiki/Campaign) | An object representing the campaign for this lead. |
| status | string | The current [status](#status) of this lead. |
| assignedTo | [User](https://github.com/jasonhoule/laravel-mailshake/wiki/User) | The user the lead is currently assigned to. |

<a name="status"></a>
##### Status
| Status | Description |
| --- | --- |
| open | The lead is open for review. |
| ignored | The lead was not worth pursuing. |
| closed | The lead turned into a successful interaction. |
| lost | The lead did not pan out. |