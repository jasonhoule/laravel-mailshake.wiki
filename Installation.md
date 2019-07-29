# Installation

Install the package via composer

`composer require jhoule/mailshake`

Publish the config file

`php artisan publish --provider="jhoule\Mailshake\MailshakeServiceProvider"`

Update the API key in config/mailshake.php

`'api-key' => 'your-api-key-here',`