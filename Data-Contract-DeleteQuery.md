## Removes the entry with the given "Id" from the "Contact" dictionary.
**Creating a client to interact with the DataService through the API.**
```php
use Brownie\BpmOnline\BpmOnline;
use Brownie\BpmOnline\Config;
use Brownie\BpmOnline\DataService\Column\ColumnFilter;
use Brownie\BpmOnline\DataService\Column\ColumnExpression;
use Brownie\BpmOnline\DataService\Contract\InsertContract;
use Brownie\BpmOnline\DataService\Contract\SelectContract;
use Brownie\BpmOnline\DataService\Contract\UpdateContract;
use Brownie\BpmOnline\DataService\Contract\DeleteContract;
use Brownie\BpmOnline\DataService\Column\Expression\ColumnPath;
use Brownie\BpmOnline\DataService\Column\Expression\ExpressionType;
use Brownie\BpmOnline\DataService\Column\Expression\Parameter;
use Brownie\HttpClient\HttpClient;
use Brownie\HttpClient\Client\CurlAdapter;
use Brownie\HttpClient\Client\CurlAdaptee;

$bpmOnline = new BpmOnline(
    new HttpClient(
        new CurlAdapter(
            new CurlAdaptee()
        )
    ),
    new Config([
        'userDomain' => 'developer',
        'userName' => 'tester',
        'userPassword' => 'SamplePassword',
    ])
);
```
userDomain - User subdomain in bpm'online.

userName - Login user to work with the API.

userPassword - User password for working with API.

### Removes the entry with the given "Id" from the "Contact" dictionary.
```php
{
    $deleteQuery = new DeleteContract('Contact');
    $deleteQuery->addFilter(new ColumnFilter(
        ColumnFilter::FILTER_COMPARE_FILTER,
        ColumnFilter::COMPARISON_EQUAL,
        new ColumnExpression(
            new ExpressionType(ExpressionType::SCHEMA_COLUMN),
            new ColumnPath('Id')
        ),
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('11D68189-CED6-DF11-9B2A-001D60E938C6')
        )
    ));
    $response = $bpmOnline->getResponse($deleteQuery);

    var_export($response);
    echo PHP_EOL . PHP_EOL;
    var_export('DeleteContract - ' . var_export((1 == $response->getRowsAffected()), true));
    echo PHP_EOL . PHP_EOL;
}
```
Execution example:
```php
Brownie\BpmOnline\DataService\Response\DeleteContract::__set_state(array(
   'fields' => 
  array (
    'rawResponse' => '{"rowsAffected":1,"nextPrcElReady":false,"success":false}',
    'jsonResponse' => NULL,
  ),
))

'DeleteContract - true'
```
