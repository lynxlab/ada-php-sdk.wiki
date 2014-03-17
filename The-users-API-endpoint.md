This page explains how to get users details, save a new user in your _ADA_ platform, edit her data and possiblity delete her from the system.

## GET the user detail
This is done by issuing a `GET` request to the `users` endpoint, passing a valid `id` for which to retreive the data. As an alternative, you can either pass the `username` or `email` parameter and the _API_ will look for a user with matching values.

Sample _PHP_ code:
```php
$user = $adasdk->get('users',array('id'=>xx));
// OR
$user = $adasdk->get('users',array('username'=>'xx'));
// OR
$user = $adasdk->get('users',array('email'=>'xx@yyyy.zzz'));
```

If the given `id`, `username` or `email` does not match any user (i.e. no user with the given passed field exists) you will get an **HTTP 404-Not Found** response header together with the following response body:
```json
{"error_code":404,"error_message":"No User Found"}
```

Else, you shall get an **HTTP 200-OK** response header together with a response body that will look like (assuming you did not asked for a return format as in the given example):
```json
{"user_id":51,"name":"John","surname":"Smith","email":"johnsmith@foobar.com","username":"johnsmith@foobar.com","layout":"","address":null,"city":null,"province":null,"country":null,"tax_code":null,"birthdate":"01\/10\/1960","birthcity":"Palo Alto","birthprovince":"","gender":null,"phone":null,"timezone":null,"zipcode":"","student_number":"","avatar":""}
```

Or, if you asked for an **XML** response:
```xml
<?xml version="1.0"?>
<users>
<user>
<user_id>51</user_id>
<name>John</name>
<surname>Smith</surname>
<email>johnsmith@foobar.com</email>
<username>johnsmith@foobar.com</username>
<layout/>
<address/>
<city/>
<province/>
<country/>
<tax_code/>
<birthdate>01/10/1960</birthdate>
<birthcity>Palo Alto</birthcity>
<birthprovince/>
<gender/>
<phone/>
<timezone/>
<zipcode/>
<student_number/>
<avatar/>
</user>
</users>
```

## POST: register a new user inside _ADA_
A minimal set of user details is needed to get a new _ADA_ user in the system: `name`, `surname`, `email` and `birthdate` are the only required fields, let the user fill in further optional data when logged in.

**Please Note**: _ADA_ will try to send an email to the passed address to inform the user that she has been registered in your platform and giving her username (same as `email`) and a temporary working link for password setup.

Sample _PHP_ code:
```php
	$userArray['name'] = 'John';
	$userArray['surname'] = 'Smith';
	$userArray['email'] = 'johnsmith@foobar.com';
	$userArray['birthdate'] = '01/10/1960'; // in DD/MM/YYYY format only
	$userArray['birthcity'] = 'Palo Alto';
	
	/**
	 * sends a post request to save the user and gets the response
	 */
	$saveResponse = $adasdk->post('users',$userArray);
```

Should you not POST all the required fields or misspell something, you'll have an **HTTP 400-Bad Request** status with a body trying to explain you what happened such as:
```json
{"error_code":400,"error_message":"Missing or Invalid User Fields: name, email"}
```

If user is successfully saved, expect a response with an **HTTP 201-Created** status and a body that will look like:
```json
{"status":"SUCCESS","user_id":"52","message":"An error occoured while emailing the user.The confirmation email has not been sent, please contact the user directly."}
```
Find in the `user_id` field the newly created user'id and in the **optional** `message` field some additional informations: in the example there was an error when emailing the user.
	**Please Note**: in typical SUCCESS save scenario, the `message` field should not even be set.

Else, you'll get an **HTTP 200-OK** status and a body informing you of the failure, with an error message:
```json
{"status":"FAILURE","message":"Check if a user exists already having passed email and username"}
```
