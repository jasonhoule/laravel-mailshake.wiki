### Jhoule\Mailshake\InternalError
InternalError extends the PHP Exception class. This exception will be thrown when a 500 error is 
received from the Mailshake API. Handles as you would a normal Exception, _getMessage()_, 
_getCode()_, etc.

#### Properties
| Property | Type | Description |
| --- | --- | --- |
| time | timestamp | The time the error occurred. |
| message | string | The error message |
| code | int | The error code. |
| file | string | The filename in which the exception was created. |
| line | int | The line number where the exception was created. |