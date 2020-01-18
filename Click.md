### Jhoule\Mailshake\Models\Click

#### Properties
| Property | Type | Description | 
| --- | --- | --- |
| id | int | A unique identifier |
| link | string | The full URL that was clicked. |
| actionDate | timestamp | A timestamp when the click occurred. |
| isDuplicate | bool | _true_ if the recipient has clicked the link more than once. |
| recipient | [Recipient](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipient) | An object representing the recipient who clicked the link |
| campaign | [Campaign](https://github.com/jasonhoule/laravel-mailshake/wiki/Campaign) | The campaign related to this clicked link. |
| parent | [SentMessage](https://github.com/jasonhoule/laravel-mailshake/wiki/SentMessage) | The parent message that contained the link. |
