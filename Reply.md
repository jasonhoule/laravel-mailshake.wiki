### Jhoule\Mailshake\Models\Reply

#### Properties
| Property | Type | Description |
| --- | --- | --- |
| id | int | A unique identifier. |
| actionDate | timestamp | The date and time the reply was sent. |
| recipient | [Recipient](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipient) | The recipient who sent the reply. |
| campaign | [Campaign](https://github.com/jasonhoule/laravel-mailshake/wiki/Campaign) | The campaign the message came from. |
| type | string | Type [type](#reply-type) of reply. |
| parent | [SentMessage](https://github.com/jasonhoule/laravel-mailshake/wiki/SentMessage) | The message that was opened. |
| subject | string | The subject of the message. |
| externalID | string | The ID of the email in the external mail account's platform. |
| externalRawMessageID | string | The ID of the message from the mail header. |
| externalConversationID | string | The ID of the email thread on the mail account platform. |
| rawBody | string | The raw HTML including tracking. |
| body | string | The HTML with the tracking stripped out. |
| plainTextBody | string | A display friendly version of the email body. | 

<a name="reply-type"></a>
##### Reply Type
| Type | Description |
| --- | --- |
| reply | A normal reply. |
| bounce | Information about why your email bounced. |
| out-of-office | An out of office reply. |
| unsubscribe | The user requested to unsubscribe. |
| delay-notification | The mail account indicated the message is still trying to be sent. |