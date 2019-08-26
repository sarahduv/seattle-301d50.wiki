# Where exactly does data go?
On a very  basic level --> a client submits a request and it then goes to the server. The server processes the request and sends it back to the client.

### The Action Attribute
This attribute defines where the data gets sent. Its value must be a valid URL. If this attribute isn't provided, the data will be sent to the URL of the page containing the form.

### The Method Attribute
This attribute defines how data is sent. The HTTP protocol provides several ways to perform a request; HTML form data can be transmitted via a number of different ones, the most common of which are the GET method and the POST method.

### The Get Method
You can think of the get method as the browser saying - "Hey server, get me this information!" Side note: don't ever use the get method when it comes to passwords, as this risks displaying it in the URL bar.

### The Post Method
You can think of the post method as the browser saying - "Hey server, take a look at this data and send me back an appropriate result!"

### Viewing HTTP Requests
HTTP requests are never shown to the user, and if you want to see them you will have to use your developer tools.

