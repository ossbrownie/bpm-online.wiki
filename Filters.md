### Fetching data using filters.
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

**Fetching data using filters.

```php
$expressionCollection = [
    new ColumnExpression(
        new ExpressionType(ExpressionType::PARAMETER),
        new Parameter('tester01@developer.dev')
    ),
    new ColumnExpression(
        new ExpressionType(ExpressionType::PARAMETER),
        new Parameter('tester02@developer.dev')
    ),
    new ColumnExpression(
        new ExpressionType(ExpressionType::PARAMETER),
        new Parameter('tester03@developer.dev')
    ),
];

$selectQuery = new SelectContract('Contact');
$selectQuery = new SelectContract('Contact');
$selectQuery
    ->addColumn(
        'Contact Name',
        'Headline name title',
        new ColumnExpression(
            new ExpressionType(ExpressionType::SCHEMA_COLUMN),
            new ColumnPath('Name')
        ),
        'ASC',
        0
    )
    ->addColumn(
        'Contact Email',
        'Headline email title',
        new ColumnExpression(
            new ExpressionType(ExpressionType::SCHEMA_COLUMN),
            new ColumnPath('Email')
        )
    )
    ->addFilter(new ColumnFilter(
        ColumnFilter::FILTER_COMPARE,
        ColumnFilter::COMPARISON_NO_START_WITH,
        new ColumnExpression(
            new ExpressionType(ExpressionType::SCHEMA_COLUMN),
            new ColumnPath('Name')
        ),
        new ColumnExpression(
            new ExpressionType(ExpressionType::PARAMETER),
            new Parameter('Mickey')
        )
    ))
    ->addFilter(new ColumnFilter(
        ColumnFilter::FILTER_IN,
        ColumnFilter::COMPARISON_NOT_EQUAL,
        new ColumnExpression(
            new ExpressionType(ExpressionType::SCHEMA_COLUMN),
            new ColumnPath('Email')
        ),
        new ColumnExpressionCollection($expressionCollection)
    ));

$response = $bpmOnline->getResponse($selectQuery);

echo PHP_EOL . PHP_EOL;
var_export($response);
echo PHP_EOL . PHP_EOL;
var_export('SelectContract::rowsAffected - ' . $response->getRowsAffected());
echo PHP_EOL . PHP_EOL;
```
**Execution example:**
```php
Brownie\BpmOnline\DataService\Response\SelectContract::__set_state(array(
   'fields' => 
  array (
    'rawResponse' => '{"rowConfig":{"Id":{"dataValueType":0},"Contact Name":{"dataValueType":1},"Contact Email":{"dataValueType":1},"Photo":{"dataValueType":16,"isLookup":true,"referenceSchemaName":"SysImage"}},"rows":[{"Contact Name":"Developer Tester Testerovich","Contact Email":"tester@developer.dev","Id":"11D68189-CED6-DF11-9B2A-001D60E938C6","Photo":""}],"notFoundColumns":[],"rowsAffected":1,"nextPrcElReady":false,"success":false}',
    'jsonResponse' => NULL,
  ),
))

'SelectContract::rowsAffected - 1'
```