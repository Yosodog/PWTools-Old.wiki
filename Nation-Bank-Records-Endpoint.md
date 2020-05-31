# Nation Bank Records Endpoint

Just like the previous Nations endpoint, the nation bank records one is very similar.

To start, create an instance of PWClient and call the nationBank method with the required and optional parameters. 

```php
$client = new \Yosodog\PWTools\PWClient("Your_API_Key");

$bank = $client->nationBank([
    "nation_id" => 10472,
    "min_tx_date" => 20200101
]);
```

This method will return the iterable class `\Yosodog\PWTools\BankRecords::class` which will contain an array of `\Yosodog\PWTools\BankRecord::class` that you can run through.

```php
foreach ($records as $record)
{
    echo $record->money."\n";
}
```

The only required parameter is `nation_id`. However, you can input as many optional parameters you'd like. The parameters match exactly what is passed to the API which you can view [here](http://politicsandwar.com/api/v2/nation-bank-recs/info). 