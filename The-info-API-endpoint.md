This page explains how to get course details.        
Please note: This is a **public** ADA endpoint, therefore no Authentication Token is needed. You may still pass the token, but it wil be ignored by the endpoint.

## GET the courses detail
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

The endpoint will return all providers courses of the provider whose name is detected by looking at the 3rd level domain of your ada installation URL.

Sample _PHP_ code:
```php
$courses = $adasdk->get('info');
```

If the detected `provider` does not match any provider name (i.e. no provider with the passed name exists) you will get an **HTTP 500-Internal Server Error** response header together with the following response body:
```json
{"error_code":500,"error_message":"Server error: provider is not set"}
```

### Response Formats
Beside the usual `JSON`, `XML` or `PHPArray` output formats you may request an rss feed in either rss1, rss2 or atom format. Please refer to the following table for supported info download formats:

Endpoint | Output Format
---------|:--------------:
info or info.json or info?format=json | JSON object (default value)
info.xml or info?format=xml | XML file
info.php or info?format=php | PHP Array
info.rss1 or info?format=rss1 | RSS 1.0 feed file
info.rss2 or info?format=rss2 | RSS 2.0 feed file
infor.atom or info?format=atom | ATOM feed file
