This page explains how to subscribe a user to a course instance.

## POST: subscribe a user to a course instance
This is done by issuing a `POST` request to the `subscriptions` endpoint, passing a valid `username` and `id_course_instance` to tell the system which user you want to subscribe to which course instance.

Sample _PHP_ code:

```php
$adasdk->post('subscriptions', array('id_course_instance'=>xx,'username'=>'xx@yyyy.zzz'));
```

If the given `id_course_instance` does not match any _ADA_ course instance you will get an **HTTP 404-Not Found** response header together with the following response body:
```json
{"error_code":404,"error_message":"Course Instance Not Found"}
```

If the given `username` does not match any user (i.e. no user with the given passed field exists) you will get an **HTTP 404-Not Found** response header together with the following response body:
```json
{"error_code":404,"error_message":"No User Found"}
```

Should you not POST all the required fields or misspell something, you'll have an **HTTP 400-Bad Request** status with a body trying to explain you what happened such as:
```json
{"error_code":400,"error_message":"Wrong Parameters"}
```

If user is successfully subscribed, expect a response with an **HTTP 20O-OK** status and a body that will look like:
```json
{"status":"SUCCESS","message":"User successfully subscribed to course instance"}
```

Else, you'll get an **HTTP 200-OK** status and a body informing you of the failure, with an error message:
```json
{"status":"FAILURE","message":"Cannot complete request, perhaps user is subscribed already?"}
```