## The World Wide Web
The **World Wide Web** (also known as **WWW**, **W3**, or simply the **Web**) is a public interconnected information system that enables content sharing over the Internet. It facilitates access to documents and other web resources "Web resource") according to specific rules of the [Hypertext Transfer Protocol](https://en.wikipedia.org/wiki/HTTP "HTTP") (HTTP).

At its basic core the WWW is a Web meaning several pages of information and at these pages we have `HyperText` that is information with embedded text that allows access other bits of information, So from a page we can go to other pages creating a multi-connected environment.
## HyperText
Hypertext is a non-linear, digital text system featuring clickable, embedded links (hyperlinks) that instantly direct users to other sections within the same document or to entirely different documents. It is the foundational technology of the World Wide Web, allowing for flexible, interactive, and non-sequential information navigation rather than linear reading.
## HTTP
The World Wide Web understands the HTTP protocol to fetch send etc things over the WWW. Because all web server are just system like computers all these devices needs to speak a standard language to understand what a system ask another system for etc The HTTP protocols sites as a barrier between two systems.

- Static HTTP REQ/RES
	Requesting something from the internet like a picture by sending an HTTP request. This picture is static doesn't change over time.
- Dynamic HTTP REQ/RES
	Like asking what the time to another system using HTTP. Because the time changes and the response is dynamic.

In order to understand how the WWW works we needs to understand the language it is speaking the HTTP.

## HTTP/1.0 (RFC 1945)

Link for the RFC : https://datatracker.ietf.org/doc/html/rfc1945

This RFC defines the HTTP protocol, this standardize the HTTP protocol format so every system works on it and understands other systems since its standardized. 

From the RFC :
```
The Hypertext Transfer Protocol (HTTP) is an application-level protocol with the lightness and speed necessary for distributed, collaborative, hypermedia information systems. It is a generic, stateless, object-oriented protocol which can be used for many tasks, such as name servers and distributed object management systems, through extension of its request methods (commands). A feature of HTTP is the typing of data representation, allowing systems to be built independently of the data being transferred.

HTTP has been in use by the World-Wide Web global information initiative since 1990. This specification reflects common usage of the protocol referred to as "HTTP/1.0".
```

Every web server, web client etc needs to follow this in order to work properly.

- **Headers**: Metadata fields that carry vital information about the request or response.
- **Paths**: The specific locations or resources you're aiming to access.
- **Arguments**: Data points that can alter or dictate the behavior of your request.
- **Form Data**: Data transferred from web forms.
- **JSON**: A popular data interchange format that's lightweight and human-readable.
- **Cookies**: Small data fragments stored on the user's computer, crucial for session management and tracking.
- **Redirects**: Methods web services use to direct your browser from one location to another.

#### HTTP format

1. Request-Line (client) = Method SP Request-URI SP HTTP-Version CRLF
	-  Method : GET, HEAD, POST
```
GET / HTTP/1.0
```

2. Status-Line (server) = HTTP-Version SP Status-Code SP Reason-Phrase CRLF
	- Status Code (tells the client what the server thinks of that request): 1xx Informational, 2xx success, 3xx Redirection, 4xx Client error, 5xx Server error
```
HTTP/1.0 200 OK
```

| Status code | def                   |
| ----------- | --------------------- |
| 200         | OK                    |
| 201         | Created               |
| 202 | Accepted |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Moved Temporarily (Found) |
| 304         | Not Modified          |
| 400         | Bad Request           |
| 401         | Unauthorized          |
| 403         | Forbidden             |
| 404         | Not Found             |
| 500         | Internal Server Error |
| 501         | Not Implemented       |
| 502         | Bad Gateway           |
| 503         | Service Unavailable   |

| Method | def                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | REQ                                                                                                                                                                                         | RES                                                                                                                                                                  |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GET    | The GET method means retrieve whatever information (in the form of an entity) is identified by the Request-URI. If the Request-URI refers to a data-producing process, it is the produced data which shall be returned as the entity in the response and not the source text of the process, unless that text happens to be the output of the process.                                                                                                                                                                                                                                                                     | **<br><br>GET /greet HTTP/1.0<br><br>Host: hello.example.com<br><br>**                                                                                                                      | **<br><br>HTTP/1.0 200 OK<br><br>Content-Type: text/html; charset=UTF-8<br><br>Content-Length: 39<br><br>  <br><br><html><body>Hello, World!</body></html><br><br>** |
| HEAD   | The HEAD method is identical to GET except that the server must not return any Entity-Body in the response. The metainformation contained in the HTTP headers in response to a HEAD request should be identical to the information sent in response to a GET request. This method can be used for obtaining metainformation about the resource identified by the Request-URI without transferring the Entity-Body itself. This method is often used for testing hypertext links for validity, accessibility, and recent modification.                                                                                      | **<br><br>HEAD /greet HTTP/1.0<br><br>Host: hello.example.com<br><br>**                                                                                                                     | **<br><br>HTTP/1.0 200 OK<br><br>Content-Type: text/html; charset=UTF-8<br><br>Content-Length: 39<br><br>**                                                          |
| POST   | The POST method is used to request that the destination server accept the entity enclosed in the request as a new subordinate of the resource identified by the Request-URI in the Request-Line. POST is designed to allow a uniform method to cover the following functions:<br><br>  o Annotation of existing resources;<br><br>  o Posting a message to a bulletin board, newsgroup, mailing <br>    list, or similar group of articles;<br><br>  o Providing a block of data, such as the result of submitting a<br>    form, to a data-handling process;<br><br>  o Extending a database through an append operation. | **<br><br>POST /greet HTTP/1.0<br><br>Host: hello.example.com<br><br>Content-Length: 11<br><br>Content-Type: application/x-www-form-urlencoded<br><br>  <br><br>name=Connor<br><br>  <br>** | **<br><br>HTTP/1.0 200 OK<br><br>Content-Length: 0<br><br>**                                                                                                         |
#### Full REQ and RES
```
request :
GET /greet HTTP/1.0
Host: hello.example.com

response :
HTTP/1.0 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: 40

<html><body>Hello, Connor!</body></html>
```

## URLs, encoding and content types

A URL (Uniform Resource Locator) is composed of a number of components :
- Scheme : protocol used to access resource
- Host : host that holds resources (server)
- Port : port for program servicing resource
- Path : identifies the specific resource 
- Query : information that the resource can use (how we want to interact with the resource)
- Fragment : client information about the resource, not passed to the server
 
format :`<scheme>://<host>:<port>/<path>?<query>#<fragment>`
example : `http://example.com:80/cat.gif?width=256&height=256#t=2s`
### Encodings
#### Request-URI 
we saw in the RFC that the request line has to be in this format : `Method SP Request-URI SP HTTP-Version CRLF`

there the request URI is a very important component of the URL and get translated in this request.

lets say we wanna get access to the `/Hello space` resource we get an issue :

```
Req :
GET /Hello World HTTP/1.0
Host: hello.example.com

Res :
HTTP/1.0 400 Bad Request
```

This error as we saw before mean that we are not properly speaking to the server, the server didn't successfully parse our request.

This is because of the space in the URI, the spaces are delimiter for the method the request-URI and the HTTP version. So putting one in the URI isn't appropriate.

The solution of this problem is encoding :
```
Unsafe: SP, <, >, ", #, %, {, }, |, \, ^, ~, [, ], `
Reserved: ;, /, ?, :, @, =, &
Unprintable: 0x00 - 0x1F, 0x7F
```

In HTTP URL can have spaces in them but they have to be encoded, the way that this unsafe character are encoded is :
![](../../Files/Attachments/Pasted%20image%2020260215050658.png)

So when writing URLs in the request we have to encode the unsafe characters.

The correct request have to be : 
```
Req :
GET /Hello%20World HTTP/1.0
Host: hello.example.com

Res :
HTTP/1.0 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: 39

<html><body>Hello, World!</body></html>
```
#### Content-Types
There is a number of content types to server a request specially in the context of posting data.
##### Form Content-type
For example having a form on the website we can specify the name and post it on the server we can declare to the server any content type it knows for example :
```
POST /greet HTTP/1.0
Host: hello.example.com
Content-Length: 11
Content-Type: application/x-www-form-urlencoded

name=Connor
```

that structure look like is that we can have a number of fields where each field is represented with its key in this case name an its value `connor` separated with `=` sign.

we could also have more value in there separated with encoding.
##### JSON content-type
Alternatively we don't have to use a form URL encoded content-type, we could use JSON.

There is reasons to choose one over the other, in this case JSON (Java Script Object Notation) this allows more structured data at a server :
```
POST /greet HTTP/1.0
Host: hello.example.com
Content-Length: 18
Content-Type: application/json

{"name": "Connor"}
```

The use cases vary it depend of the server, imagine browsing a website and there is a form where you type your name and submit imagine that it post a form URL encoded content type to the server and the server will look at that content type and understand that.

For more hierarchical data that the server have to handle and we might be building these complex objects we want to send to the server we will choose to use JSON.

One common paradigm with the WWW is JSON restful API that is this programming layers of i want to interact with this remote server and start making requests where we don't care about HTML and web pages we just need remote computation making these API requests out to the server and getting API responses back this commonly uses JSON content type

Pushing data with JSON to the server to compute it very quickly and returns complex results not meant to be viewed in the browser.

## Making requests

Use `curl`, `nc` or the Python `requests` library. #todo
