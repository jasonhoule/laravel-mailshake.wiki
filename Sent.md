### Jhoule\Mailshake\Models\Sent

#### Properties
| Property | Type | Description | 
| --- | --- | --- |
| id | int | A unique identifier. |
| actionDate | timestamp | The date and time the message was sent. |
| recipient | [Recipient](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipient) | The recipient who received the message. |
| campaign | [Campaign](https://github.com/jasonhoule/laravel-mailshake/wiki/Campaign) | The campaign in which the message was sent. |
| type | string | _campaign_ or _one-off_ message. |
| message | [Message](https://github.com/jasonhoule/laravel-mailshake/wiki/Message) | The campaign message. _one-off_ message will not have this field populated. |
| from | [EmailAddress](https://github.com/jasonhoule/laravel-mailshake/wiki/EmailAddress) | The person who sent the email. |
| to | [EmailAddress](https://github.com/jasonhoule/laravel-mailshake/wiki/EmailAddress) | The person who received the email. |
| subject | string | The subject of the email. |
| externalID | string | The ID of the email accounts platform. |
| externalRawMessageID | string | The ID of the message from the email headers. |
| externalConversationID | string | The ID of the email thread on the accounts platform. |
| rawBody | string | The raw HTML including tracking. |
| body | string | The HTML with the tracking stripped. |
| plainTextBody| string | A display friendly version of the email body. |