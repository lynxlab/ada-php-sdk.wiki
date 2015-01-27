This paragraph assumes you've succesfully got your app credentials as described in the [Setup](https://github.com/lynxlab/ada-php-sdk/wiki/Setup) page.

## Access the _ADA API_ using the _ADA PHP SDK_

This paragraph describes how to access the _API_ endpoints in a _PHP_ application.

1. Clone, Fork or download the source code

2. Configure it with your Switcher's client_id and secret provided by the _ADA_ platform:
    
    ```php    
    require_once 'src/AdaSdk.php';
    $config = array(
        'applicationName' => 'YOUR_OWN_APP_NAME',
        'clientID'=>'YOUR_CLIENT_ID',
        'clientSecret'=>'YOUR_CLIENT_SECRET',
        'url'=>'YOUR_ADA_INSTALLATION_URL',
        'silentMode'=>true
    );
    ```


    The `applicationName` is any string of your own that will identify your application in browser session and basically prevents session variables to overlap.
    You can comment or set `silentMode` to `false` to not have `AdaSdkException` thrown if an error is returned from the _API_ call.
    
3. Instantiate a new AdaSdk object and use it:
    ```php
    $adasdk = new \ADASdk\AdaSdk($config);	
	/**
	 * load a user in json format
	 */
	$user = $adasdk->get('users',array('id'=>A_USER_ID));
    ```

Each endpoint shall accept GET, POST, PUT or DELETE request depending on the resource type it's dealing with. _ADA PHP SDK_ exposes the `get`, `post`, `put`, and `delete` methods for easy access. Please refer to each endpoint documentation for further details, as well as for expected and returned variables listings. 

## Ask for a specific response format

The _ADA API_ supports **json**, **xml** and **serialized PHP array** reposnse types.
To ask for your preferred one, just append the format you'd like as an endpoint request extension as described in the following table:

Endpoint extension| Meaning | Example (useless to click, it won't work)
:-----------------|:-------:|:--------
_NO EXTENSION_    | default to JSON | http://ada.lynxlab.com/api/v1/users?id=xx
.json | JSON encoded representation of asked resource | http://ada.lynxlab.com/api/v1/users.json?id=xx
.xml | XML representation of asked resource | http://ada.lynxlab.com/api/v1/users.xml?id=xx
.php | PHP serialized array representation of asked resource | http://ada.lynxlab.com/api/v1/users.php?id=xx

Unless explictly stated, this is a **general rule** for the whole _ADA API_ system.

## General Error HTTP status and message

HTTP status code|_ADA API_ Response body|When does this happens?
:---------------|:------|:----------------------
400|URL is malformed|You tried to access an endpoint that does not exists, or passed parameters in an unsupported way
400|Unsupported Output Format|You asked for an unsupported response format
401|access_token is invalid or not authorized|Invalid or not authorized **OAuth2** access_token: this should never happen when using the _ADA PHP SDK_

