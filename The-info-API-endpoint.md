This page explains how to get course details.

## GET the course detail
This is done by issuing a `GET` request to the `info` endpoint and has the following behaviour:

### 1. MULTIPROVIDER ADA environment

The endpoint will return all providers courses unless the provider `parameter` is passed and only the  course of the passed provider are returned.

Sample _PHP_ code:
```php
$courses = $adasdk->get('info');
// OR
$user = $adasdk->get('info',array('provider'=>'xx'));
```

If the given `provider` does not match any provider name (i.e. no provider with the passed name exists) you will get an **HTTP 404-Not Found** response header together with the following response body:
```json
{"error_code":404,"error_message":"Selected provider <passed_name> is not found in the DB"}
```

Else, you shall get an **HTTP 200-OK** response header together with a response body that will hold the requested informations as specified below.

### 2. NON-MULTIPROVIDER ADA environment