The _ADA PHP SDK_ assumes you have an up and running version of the _ADA_ platform.
This topic is not covered in this documentation, for further reading please see the [_ADA_ README file] (https://github.com/lynxlab/ada/blob/master/README.md)

## Authorize your application
The _ADA API_ provides a standard **OAuth2** authentication server to which you must supply a **clientID** and **clientSecret** pair that will enable your application to act on your behalf.

Nothing to be worried about, using the _ADA PHP SDK_ will take care of all the authentication process for you once you provide a valid **clientID** and **clientSecret** pair in its config array.

At time of writing, _API_ access is only granted to an _ADA **Switcher**_ user type so to obtain your **clientID** and **clientSecret** you have to login with _Switcher_ credentials to your _ADA_ platform.
Then, navigate to the **apps** module (usually by clicking on the do/Applications menu item) and click on the **Generate API App ID and Secret NOW!** button. 

Congratulations! You've just authorized your app to access the _ADA_ system.

Copy the given credentials, and please read the [accessing the _ADA API_ section] (https://github.com/lynxlab/ada-php-sdk/wiki/Accessing-the-ADA-API).