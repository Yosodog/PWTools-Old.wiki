# Nations Endpoint

In order to interact with the nations endpoint, call the 'nations' method in the PWClient class.

```php
$client = new \Yosodog\PWTools\PWClient("Your_API_Key");

$nations = $client->nations([
    "alliance_id" => 877,
    "alliance_position" => "2,3,4,5",
    "v_mode" => 0,
    "min_cities" => 7,
    "max_cities" => 14
]);
```

This will return an instance of `\Yosodog\PWTools\Nations::class` which is iterable and contains an array of `\Yosodog\PWTools\Nation::class'`. You can iterate through the Nations using:

```php
foreach ($nations as $nation)
{
    echo $nation->leader."\n";
}
```

Accepted parameters match exactly what the API requires. You can view those requirements [here](http://politicsandwar.com/api/v2/nations/info). All parameters should be passed as an array. On any of the parameters that can have multiple inputs, convert the value to a string that's comma-delimited. For example, the `alliance_id` parameter can be set as `877` for a single alliance, or `877,831,1584` for multiple alliances.