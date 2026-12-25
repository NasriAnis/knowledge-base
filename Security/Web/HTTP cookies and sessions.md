These application in the WWW has not to be simple static web apps, they can be more sophisticated and not just static serving resources like what we see these days they are remote programs.

Remote programs are like programs sitting on some remote server (not on our own system) and we get the browser to interact with that remote server speaking HTTP.

Complex programs has a concept called state, that allows login etc we can interact with the program and the state of the program evolves with time and get to store data keep it push that to other people etc

The issue with state in the Web is that HTTP is a stateless protocol, so how are we maintaining a concept of state if our protocol is stateless.

we saw previously that we can POST to some resources with a name and that updates the name, so when doing that its not the protocol that's being state-full its the web app that its being state-full and we are replacing some value in the web app.

So by a stateless protocol we mean for example lets say we have a program that we can log into using this request :

```
POST /login HTTP/1.0
Host: account.example.com
Content-Length: 32
Content-Type: application/x-www-form-urlencoded

username=Connor&password=password
```

we can get a reply from this but future one no longer understands that i am logged in because the protocol itself is stateless.

We need the protocol to keep track of that, but its not one of the features of HTTP since its stateless.

The solution for this problem is HTTP cookies.
### HTTP Cookies
So when posting the login the Server sets in the response a header : `Set-Cookie` that the client includes in future requests with the header : `Cookie`.

example :
```
Req :
	POST /login HTTP/1.0
	Host: account.example.com
	Content-Length: 32
	Content-Type: application/x-www-form-urlencoded
	
	username=Connor&password=password

Ress :
	HTTP/1.0 302 Moved Temporarily
	Location: http://account.example.com/
	Set-Cookie: authed=Connor

Login redirect request :
	GET / HTTP/1.0
	Host: account.example.com
	Cookie: authed=Connor

Login redirect response :
	HTTP/1.0 200 OK
	Content-Type: text/html; charset=UTF-8
	Content-Length: 40
	Connection: close
	
	<html><body>Hello, Connor!</body></html>
```

we get the 302 status code to say to use the cookie to continue and connect make another request to the location specifies in the response using the set-cookie. So the browser follows and resend a request.

The sever now understand that there is a state embedded with that cookie.

This concept of cookie can be used for malicious intent as stealing it and using it to connect to someones session.

What if we crafted a HTTP Login direct request but with a cookie that we declare, we choose and not one the server provide :

```
Req :
	GET / HTTP/1.0
	Host: account.example.com
	Cookie: authed=admin

Res :
	HTTP/1.0 200 OK
	Content-Type: text/html; charset=UTF-8
	Content-Length: 39
	Connection: close
	
	<html><body>Hello, admin!</body></html>
```

We just get a normal response, this is because the protocol is stateless its not keeping track that we made a login request and just use a cookie with your username and that just to keep track of the state, its just using cookies.

There is a little bit of a security concern. The solution to this is to use session IDs
### Session ID
when we make a request :

```
Req :
	POST /login HTTP/1.0
	Host: account.example.com
	Content-Length: 32
	Content-Type: application/x-www-form-urlencoded
	
	username=Connor&password=password

Res :
	HTTP/1.0 302 Moved Temporarily
	Location: http://account.example.com/
	Set-Cookie: session_id=A1B2C3D4

Login redirect req :
	GET / HTTP/1.0
	Host: account.example.com
	Cookie: session_id=A1B2C3D4

Login redirect res :
	HTTP/1.0 200 OK
	Content-Type: text/html; charset=UTF-8
	Content-Length: 40
	Connection: close
	
	<html><body>Hello, Connor!</body></html>
```

This session id is a difficult to guess as it is cryptographic made that the Server creates and store in the data base with our account associated with it.

things like themes setting etc can be placed into cookies since its not that important but other things that needs security the server have to use session-IDs.
