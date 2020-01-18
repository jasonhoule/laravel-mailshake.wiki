# How to use Laravel Mailshake

There are two different ways to interact with the Mailshake API. You may instantiate and send the request yourself of use static methods on the respective endpoint classes.

Each type in the Mailshake API has it's own class which can be used to send requests. These include:

* [Activity](https://github.com/jasonhoule/laravel-mailshake/wiki/Activity)
* [Campaign](https://github.com/jasonhoule/laravel-mailshake/wiki/Campaign)
* [Leads](https://github.com/jasonhoule/laravel-mailshake/wiki/Leads)
* [Mailshake](https://github.com/jasonhoule/laravel-mailshake/wiki/Mailshake)
* [Push](https://github.com/jasonhoule/laravel-mailshake/wiki/Push) 
* [Recipients](https://github.com/jasonhoule/laravel-mailshake/wiki/Recipients)
* [Senders](https://github.com/jasonhoule/laravel-mailshake/wiki/Senders)
* [Team](https://github.com/jasonhoule/laravel-mailshake/wiki/Team)

## Using the facades

The facade classes contain static methods used for making calls to each Mailshake endpoint. This will handle instantiating the request and sending it in a single method call.

```php
$response = Recipients::add('123456', true, false, null, ['jason@jasonhoule.com']);
```
    
## Using the request classes
If you wish to instantiate the request yourself, you may do so. Every request has a _get()_ method which will send the request and return the response from the API in a Laravel friendly format.

```php
$request = new Add();
$response = $request->get('123456', true, false, null, ['jason@jasonhoule.com']);
```    
    
## Responses
The responses returned have corresponding objects for the request type. For example, the add recipient API endpoint returns an AddRecipientsRequest model. Laravel Mailshake _Recipients::add()_ will return an AddRecipientRequest object. In the case where multiple items are expected a Collection will be returned. 
