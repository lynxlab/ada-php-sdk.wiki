The _ADA PHP SDK_ will handle the generation of a valid **access token** ,so you should not need this kind of information, but if you want to get one by yourself you must make a request to the `token` _API_ access point passing it the generated clientID and Secret.

A *curl* example is:

**using HTTP Basic Authentication**

```bash
$ curl -u TestClient:TestSecret https://ada.lynxlab.com/api/token -d 'grant_type=client_credentials'
```

**using a POST request**

```bash
$ curl https://ada.lynxlab.com/api/token -d 'grant_type=client_credentials&client_id=TestClient&client_secret=TestSecret'
```

Sample response is:

```
{"access_token":"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx","expires_in":3600,"token_type":"bearer","scope":null}
```