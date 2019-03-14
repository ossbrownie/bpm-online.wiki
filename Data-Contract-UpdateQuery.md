### Updates the values of the "Phone" and "Email" fields in an entry in the "Contact" dictionary with the specified value of the "Id" field.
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
