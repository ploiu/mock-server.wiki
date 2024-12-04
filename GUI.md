# GUI
The browser gui is the simplest way to configure the server, and the only way to view request/response logs (aside from 1 line logged to the console)

## Route Editor
On opening the ui, you will be met with a list of your configured routes and a space to edit them. This is the `route editor` page. Clicking on the `Route Editor` button will navigate to this page. 

Routes are listed on the left, each with an `enabled` toggle that enables/disables that route, and a `delete` button that permanently deletes the route when clicked. Clicking on the route will open the editor to change route properties
>[!IMPORTANT]
> Be sure when done editing to click the save button that shows up at the bottom right corner when there are changes

![image](https://github.com/user-attachments/assets/a6bf3a40-91f5-4f95-ba30-d7236a26c4aa)

The url editor highlights [path and query variables](https://github.com/ploiu/mock-server/wiki/Url-Format#path-and-query-variable-syntax), making it easy to see which parts of the url are variable. 

### Passthrough Routes
Routes with the `passthrough` route type selected will show fewer options, and will forward the entire request to the redirect url

![image](https://github.com/user-attachments/assets/7a9dfde9-926e-49ea-a1cd-631ad9569424)

## Request/Response Log
Clicking the `Route Log` button navigates to the route log page. This contains a list of all requests made to the server since this ui page was opened up. 

### Matched Routes
Each matched route generates a log that shows the http method, url, and http status code (when the response is returned). 
![image](https://github.com/user-attachments/assets/bcd4b875-41a9-4a38-81c0-fed035eb2fd2)


Clicking on a log entry expands it to allow you to view the request and response information
![image](https://github.com/user-attachments/assets/03ef649d-b4f5-439d-9296-f89f1e30b8d4)

### Unmatched Routes
Requests that did not match any configured route will show a log saying that no route was found
![image](https://github.com/user-attachments/assets/297a8ed9-1ba6-4d41-b4c7-86798d2155dd)

### Clearing Logs
clicking on the trash can button at the bottom right will clear logs delivered to the browser

