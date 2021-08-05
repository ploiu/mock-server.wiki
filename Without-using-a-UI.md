Sometimes you don't want to use a GUI, or you're not able to due to certain limits. This page will tell you how to create routes without the use of the UI.

# Config Location
By default, the config file is located at `./config.json`. This can be changed by passing the `--config` flag when running the mock server and specifying a location.

# Config Format
```js
{
  "configVersion": "1.0",
  "routes": [
    {
      "title": "string",
      "url": "string", // must start with a /
      "method": "string", // GET|PUT|POST|DELETE|HEAD|CONNECT|TRACE|OPTIONS|PATCH
      "responseHeaders": {
        "headerName": "headerValue"
      },
      "response": "string", // raw json works as well
      "responseStatus": 200 // any valid http status code
    }
  ]
}
```

The response may use variables from the url (see [here](https://github.com/ploiu/mock-server/wiki/Url-Format#path-and-query-variable-syntax) on how to use url variables), the format for this is `{{variableName:defaultValue}}`

An example config file with a single route may look like this:
```json
{
  "configVersion": "1.0",
  "routes": [
    {
      "title": "Example Route",
      "url": "/HelloWorld/:name?:age",
      "method": "GET",
      "responseHeaders": {
        "Content-Type": "text/plain"
      },
      "response": "Hello, {{name}}! You are {{age}} years old",
      "responseStatus": 200
    }
  ]
}
```
# Updating config during runtime
You can update the routes that the server listens for without having to restart the server. All you have to do is save your route file and make a `POST` request to the server's `/refreshConfig` route. By default, the url to hit this will be `http://localhost:8000/refreshConfig`

# Route Log
The route log exists in the command line version, though it is slimmed down compared to the UI. While you can see if a request hit the server, you cannot see the headers or body. This is to prevent large request headers and bodies from completely filling up the console:<br>
![command line route log](https://github.com/ploiu/mock-server/blob/wiki_assets/routeLog.png)