Welcome to the PWTools wiki!

In order to get started, ensure that you have PHP version 7.3 or above and composer installed.

Now require this library but running the following:

```php
composer require yosodog/pwtools
```

Once installed, initialize the PWClient class. This class is your interface between your application and the PW API.

```php
$client = new \Yosodog\PWTools\PWClient("Your_API_Key");
```

After that, you can begin to interact with the PW API.