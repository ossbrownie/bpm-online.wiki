### Creates an entry in the "Contact" dictionary with filled "Name", "Phone", "Job" fields.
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

**Creates an entry in the "Contact" dictionary with filled "Name", "Phone", "Job" fields.**

```php
{
    $insertQuery = new InsertContract('Contact');
    $insertQuery->addColumn(
        'Name',
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('Developer Tester Testerovich')
        )
    );
    $insertQuery->addColumn(
        'Phone',
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('+123456789000')
        )
    );
    $insertQuery->addColumn(
        'Job',
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('11D68189-CED6-DF11-9B2A-001D60E938C6', Parameter::GUID)
        )
    );
    $response = $bpmOnline->getResponse($insertQuery);

    echo PHP_EOL . PHP_EOL;
    var_export($response);
    echo PHP_EOL . PHP_EOL;
    var_export('InsertContract - ' . var_export(($response->getSuccess() && (1 == $response->getRowsAffected())), true));
    echo PHP_EOL . PHP_EOL;
}
```
**Execution example:**
```php
Brownie\BpmOnline\DataService\Response\InsertContract::__set_state(array(
   'fields' => 
  array (
    'rawResponse' => '{"id":"11D68189-CED6-DF11-9B2A-001D60E938C6","rowsAffected":1,"nextPrcElReady":false,"success":true}',
    'jsonResponse' => NULL,
  ),
))

'InsertContract - true'
```