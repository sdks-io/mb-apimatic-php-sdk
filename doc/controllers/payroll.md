# Payroll

```php
$payrollController = $client->getPayrollController();
```

## Class Name

`PayrollController`

## Methods

* [Get Commissions](../../doc/controllers/payroll.md#get-commissions)
* [Get Scheduled Service Earnings](../../doc/controllers/payroll.md#get-scheduled-service-earnings)
* [Get Time Cards](../../doc/controllers/payroll.md#get-time-cards)
* [Get Tips](../../doc/controllers/payroll.md#get-tips)


# Get Commissions

A staff authorization token is not required for this endpoint, but if one is passed, its permissions are honored. Depending on the access permissions configured for the staff member whose token is passed,
the endpoint returns either only the payroll information for that staff member or it returns the payroll information for all staff members.

```php
function getCommissions(
    string $version,
    string $siteId,
    ?string $authorization = null,
    ?\DateTime $requestEndDateTime = null,
    ?int $requestLimit = null,
    ?int $requestLocationId = null,
    ?int $requestOffset = null,
    ?int $requestStaffId = null,
    ?\DateTime $requestStartDateTime = null
): GetCommissionsResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `?string` | Header, Optional | A staff user authorization token. |
| `requestEndDateTime` | `?DateTime` | Query, Optional | The end of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br /><br>Default: **Today’s date**<br><br>* If you do not supply an `EndDateTime`, the data returns for the period from the `StartDateTime` that you supply to today’s date.<br>* If you do not supply an `EndDateTime` or a `StartDateTime`, data returns for the seven days prior to today’s date. |
| `requestLimit` | `?int` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `?int` | Query, Optional | A LocationId that you want to retrieve payroll information for. If you do not supply a `LocationId`, data from all locations is returned. |
| `requestOffset` | `?int` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffId` | `?int` | Query, Optional | A list of staff IDs that you want to retrieve payroll information for. If you do not supply a `StaffId`, all active staff members return, ordered by staff ID. |
| `requestStartDateTime` | `?DateTime` | Query, Optional | The beginning of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br><br>* If you do not supply a `StartDateTime`, data returns for the seven days prior to the `EndDateTime` that you supply.<br>* If you do not supply either a `StartDateTime` or an `EndDateTime`, the data returns for seven days prior to today’s date. |

## Response Type

[`GetCommissionsResponse`](../../doc/models/get-commissions-response.md)

## Example Usage

```php
$version = '6';

$siteId = '-99';

$authorization = 'authorization6';

$requestEndDateTime = DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z');

$requestLimit = 62;

$requestLocationId = 90;

$requestOffset = 100;

$requestStaffId = 180;

$requestStartDateTime = DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z');

$payrollController = $client->getPayrollController();

try {
    $result = $payrollController->getCommissions(
        $version,
        $siteId,
        $authorization,
        $requestEndDateTime,
        $requestLimit,
        $requestLocationId,
        $requestOffset,
        $requestStaffId,
        $requestStartDateTime
    );
    echo 'GetCommissionsResponse:';
    var_dump($result);
} catch (ApiException $exp) {
    echo 'Caught:', $exp;
}
```


# Get Scheduled Service Earnings

A staff authorization token is not required for this endpoint, but if one is passed, its permissions are honored. Depending on the access permissions configured for the staff member whose token is passed, the endpoint returns either only the payroll information for that staff member or it returns the payroll information for all staff members.

Note that if a staff member is not paid for a class, earnings of zero are returned by this endpoint.

Note that this endpoint calculates both bonus and no-reg rates for assistants.These rates are not supported by the Payroll report in the web interface.

Note that this endpoint returns both the teacher’s adjusted rate and the assistant’s pay rate when the assistant is paid by the teacher.The Payroll report in the web interface only returns the teacher’s adjusted rate.

```php
function getScheduledServiceEarnings(
    string $version,
    string $siteId,
    ?string $authorization = null,
    ?\DateTime $requestEndDateTime = null,
    ?int $requestLimit = null,
    ?int $requestLocationId = null,
    ?int $requestOffset = null,
    ?int $requestScheduledServiceId = null,
    ?string $requestScheduledServiceType = null,
    ?int $requestStaffId = null,
    ?\DateTime $requestStartDateTime = null
): GetScheduledServiceEarningsResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `?string` | Header, Optional | A staff user authorization token. |
| `requestEndDateTime` | `?DateTime` | Query, Optional | The end of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br /><br>Default: **Today’s date**<br><br>* If you do not supply an `EndDateTime`, the data returns for the period from the `StartDateTime` that you supply to today’s date.<br>* If you do not supply an `EndDateTime` or a `StartDateTime`, data returns for the seven days prior to today’s date. |
| `requestLimit` | `?int` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `?int` | Query, Optional | A LocationId that you want to retrieve payroll information for. If you do not supply a `LocationId`, data from all locations is returned. |
| `requestOffset` | `?int` | Query, Optional | Page offset, defaults to 0. |
| `requestScheduledServiceId` | `?int` | Query, Optional | Filters the results to a single scheduled service. This parameter must be used with a single ScheduledServiceType. |
| `requestScheduledServiceType` | `?string` | Query, Optional | Filters the results to schedule service earnings for specific types of services. Possible values:<br><br>* Class<br>* Appointment |
| `requestStaffId` | `?int` | Query, Optional | A list of staff IDs that you want to retrieve payroll information for. If you do not supply a `StaffId`, all active staff members return, ordered by staff ID. |
| `requestStartDateTime` | `?DateTime` | Query, Optional | The beginning of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br><br>* If you do not supply a `StartDateTime`, data returns for the seven days prior to the `EndDateTime` that you supply.<br>* If you do not supply either a `StartDateTime` or an `EndDateTime`, the data returns for seven days prior to today’s date. |

## Response Type

[`GetScheduledServiceEarningsResponse`](../../doc/models/get-scheduled-service-earnings-response.md)

## Example Usage

```php
$version = '6';

$siteId = '-99';

$authorization = 'authorization6';

$requestEndDateTime = DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z');

$requestLimit = 62;

$requestLocationId = 90;

$requestOffset = 100;

$requestScheduledServiceId = 216;

$requestScheduledServiceType = 'request.scheduledServiceType6';

$requestStaffId = 180;

$requestStartDateTime = DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z');

$payrollController = $client->getPayrollController();

try {
    $result = $payrollController->getScheduledServiceEarnings(
        $version,
        $siteId,
        $authorization,
        $requestEndDateTime,
        $requestLimit,
        $requestLocationId,
        $requestOffset,
        $requestScheduledServiceId,
        $requestScheduledServiceType,
        $requestStaffId,
        $requestStartDateTime
    );
    echo 'GetScheduledServiceEarningsResponse:';
    var_dump($result);
} catch (ApiException $exp) {
    echo 'Caught:', $exp;
}
```


# Get Time Cards

This endpoint returns information for all locations. The **View reports for all locations permission **is not supported for staff auth tokens.

```php
function getTimeCards(
    string $version,
    string $siteId,
    ?string $authorization = null,
    ?\DateTime $requestEndDateTime = null,
    ?int $requestLimit = null,
    ?int $requestLocationId = null,
    ?int $requestOffset = null,
    ?int $requestStaffId = null,
    ?\DateTime $requestStartDateTime = null
): GetTimeCardsResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `?string` | Header, Optional | A staff user authorization token. |
| `requestEndDateTime` | `?DateTime` | Query, Optional | The end of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br /><br>Default: **Today’s date**<br><br>* If you do not supply an `EndDateTime`, the data returns for the period from the `StartDateTime` that you supply to today’s date.<br>* If you do not supply an `EndDateTime` or a `StartDateTime`, data returns for the seven days prior to today’s date. |
| `requestLimit` | `?int` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `?int` | Query, Optional | A LocationId that you want to retrieve payroll information for. If you do not supply a `LocationId`, data from all locations is returned. |
| `requestOffset` | `?int` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffId` | `?int` | Query, Optional | A list of staff IDs that you want to retrieve payroll information for. If you do not supply a `StaffId`, all active staff members return, ordered by staff ID. |
| `requestStartDateTime` | `?DateTime` | Query, Optional | The beginning of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br><br>* If you do not supply a `StartDateTime`, data returns for the seven days prior to the `EndDateTime` that you supply.<br>* If you do not supply either a `StartDateTime` or an `EndDateTime`, the data returns for seven days prior to today’s date. |

## Response Type

[`GetTimeCardsResponse`](../../doc/models/get-time-cards-response.md)

## Example Usage

```php
$version = '6';

$siteId = '-99';

$authorization = 'authorization6';

$requestEndDateTime = DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z');

$requestLimit = 62;

$requestLocationId = 90;

$requestOffset = 100;

$requestStaffId = 180;

$requestStartDateTime = DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z');

$payrollController = $client->getPayrollController();

try {
    $result = $payrollController->getTimeCards(
        $version,
        $siteId,
        $authorization,
        $requestEndDateTime,
        $requestLimit,
        $requestLocationId,
        $requestOffset,
        $requestStaffId,
        $requestStartDateTime
    );
    echo 'GetTimeCardsResponse:';
    var_dump($result);
} catch (ApiException $exp) {
    echo 'Caught:', $exp;
}
```


# Get Tips

A staff authorization token is not required for this endpoint, but if one is passed, its permissions are honored. Depending on the access permissions configured for the staff member whose token is passed,
the endpoint returns either only the payroll information for that staff member or it returns the payroll information for all staff members.
This endpoint returns information for all locations.The** View reports for all locations **permission is not supported for staff auth tokens.

```php
function getTips(
    string $version,
    string $siteId,
    ?string $authorization = null,
    ?\DateTime $requestEndDateTime = null,
    ?int $requestLimit = null,
    ?int $requestLocationId = null,
    ?int $requestOffset = null,
    ?int $requestStaffId = null,
    ?\DateTime $requestStartDateTime = null
): GetTipsResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `?string` | Header, Optional | A staff user authorization token. |
| `requestEndDateTime` | `?DateTime` | Query, Optional | The end of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br /><br>Default: **Today’s date**<br><br>* If you do not supply an `EndDateTime`, the data returns for the period from the `StartDateTime` that you supply to today’s date.<br>* If you do not supply an `EndDateTime` or a `StartDateTime`, data returns for the seven days prior to today’s date. |
| `requestLimit` | `?int` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `?int` | Query, Optional | A LocationId that you want to retrieve payroll information for. If you do not supply a `LocationId`, data from all locations is returned. |
| `requestOffset` | `?int` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffId` | `?int` | Query, Optional | A list of staff IDs that you want to retrieve payroll information for. If you do not supply a `StaffId`, all active staff members return, ordered by staff ID. |
| `requestStartDateTime` | `?DateTime` | Query, Optional | The beginning of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br><br>* If you do not supply a `StartDateTime`, data returns for the seven days prior to the `EndDateTime` that you supply.<br>* If you do not supply either a `StartDateTime` or an `EndDateTime`, the data returns for seven days prior to today’s date. |

## Response Type

[`GetTipsResponse`](../../doc/models/get-tips-response.md)

## Example Usage

```php
$version = '6';

$siteId = '-99';

$authorization = 'authorization6';

$requestEndDateTime = DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z');

$requestLimit = 62;

$requestLocationId = 90;

$requestOffset = 100;

$requestStaffId = 180;

$requestStartDateTime = DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z');

$payrollController = $client->getPayrollController();

try {
    $result = $payrollController->getTips(
        $version,
        $siteId,
        $authorization,
        $requestEndDateTime,
        $requestLimit,
        $requestLocationId,
        $requestOffset,
        $requestStaffId,
        $requestStartDateTime
    );
    echo 'GetTipsResponse:';
    var_dump($result);
} catch (ApiException $exp) {
    echo 'Caught:', $exp;
}
```

