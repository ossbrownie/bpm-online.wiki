## Batch requests are used to minimize calls to the DataService service, which, in turn, significantly improves application performance.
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

**Executes batch request for adding two records.**

```php
{
    $insertQuery1 = new InsertContract('Contact');
    $insertQuery1->addColumn(
        'Name',
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('Developer Tester Testerovich 1')
        )
    );
    $insertQuery1->addColumn(
        'Phone',
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('+123456789000')
        )
    );
    $insertQuery1->addColumn(
        'Job',
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('11D68189-CED6-DF11-9B2A-001D60E938C6', Parameter::GUID)
        )
    );

    $insertQuery2 = new InsertContract('Contact');
    $insertQuery2->addColumn(
        'Name',
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('Developer Tester Testerovich 2')
        )
    );
    $insertQuery2->addColumn(
        'Phone',
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('+123456789123')
        )
    );
    $insertQuery2->addColumn(
        'Job',
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('11D68189-CED6-DF11-9B2A-001D60E938C6', Parameter::GUID)
        )
    );

    $batchQuery = new BatchContract();
    $batchQuery
        ->addContract($insertQuery1)
        ->addContract($insertQuery2);

    $response = $bpmOnline->getResponse($insertQuery);

    echo PHP_EOL . PHP_EOL;
    var_export($response);
    echo PHP_EOL . PHP_EOL;
}
```
**Execution example:**
```php
array (
  0 => 
  Brownie\BpmOnline\DataService\Response\InsertContract::__set_state(array(
     'fields' => 
    array (
      'rawResponse' => '{"id":"c283381b-181d-4d45-9621-faee12e6ce07","rowsAffected":1,"nextPrcElReady":false,"success":true}',
      'jsonResponse' => NULL,
    ),
  )),
  1 => 
  Brownie\BpmOnline\DataService\Response\InsertContract::__set_state(array(
     'fields' => 
    array (
      'rawResponse' => '{"id":"debfc910-edc3-4e85-ad64-9db67cdf1938","rowsAffected":1,"nextPrcElReady":false,"success":true}',
      'jsonResponse' => NULL,
    ),
  )),
)
```