### Jhoule\Mailshake\Models\Open

#### Properties
| Property | Type | Description |
| --- | --- | --- |
| id | int | A unique identifier. |
| actionDate | timestamp | The time and date the action was performed. |
| isDuplicate | bool | _true_ if the action was performed more than once. |
| recipient | [Recipient](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipient) | The recipient who opened the email. |
| campaign | [Campaign](https://github.com/jasonhoule/laravel-mailshake/wiki/Campaign) | The campaign for this email. |
| parent | [SentMessage](https://github.com/jasonhoule/laravel-mailshake/wiki/SentMessage) | The message that was opened. |