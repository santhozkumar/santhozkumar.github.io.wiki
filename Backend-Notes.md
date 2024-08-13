In HTTP/1.0, only one http request could be sent over a single TCP Connection, unless   
Connection:Keep-alive header is used. HTTP/1.1 allows upto 6 concurrent request per   
domain. these limitations made developers resort to techniques like [domain sharding](https://developer.mozilla.org/en-US/docs/Glossary/Domain_sharding)  
and [css sprites](https://css-tricks.com/css-sprites/). 

HTTP2 supports unlimited concurrent requests making domain sharding an obsolete requirement when HTTP/2 is enabled

Read this later for HOL blocking issue:
https://engineering.cred.club/head-of-line-hol-blocking-in-http-1-and-http-2-50b24e9e3372
## HTTP/2

find what is Frames, Message, Streams


## Old techniques to overcome latency pains in HTTP/1.1
### Spriting
Getting a single big image in HTTP 1.1 is much faster than getting 100 smaller individual ones.  
So combine multiple small images to form a single larger image.   
Then, using JavaScript or CSS, you “cut out” pieces of that big image to show smaller individual ones

### Inlining

data URLs embedded in the CSS file

```css
.icon1 {
    background: url(data:image/png;base64,<data>) no-repeat;
}
```

### Concatentation
Instead of a lot of different JavaScript files. Use bundling tools to combine/minify  
the javascript files to get a single large file. downside, not easy to debug


### Sharding
Today clients can use from six to eight connections per host name.
Putting images or similar resources on a separate host name that doesn't use any cookies,  
as the size of cookies these days can be quite significant. By using cookie-free image hosts, you can sometimes increase  
performance simply by allowing much smaller HTTP

## HTTP/1.1 vs HTTP/2

- Rather than the text format that HTTP/1.1 uses, HTTP/2 is a binary format  

### Prioritization
HTTP/2 offers a feature called weighted prioritization. This allows developers to decide which page resources will load first, every time. In HTTP/2, when a client makes a request for a webpage, the server sends several streams of data to the client at once, instead of sending one thing after another. This method of data delivery is known as multiplexing. Developers can assign each of these data streams a different weighted value, and the value tells the client which data stream to render first

### Server Push

add a specially formatted Link header to the response. **Only relative links** will be pushed by cloudfare(yet to verify), which means it won't work with third party resources
```
Link: </asset/to/push.js>; rel=preload; as=script
```
![Server Push](https://blog.cloudflare.com/content/images/2016/04/http2-server-push-2.png)

## Common Middlewares

- RequestID Generation Middleware
- Request Logging Middleware
- CORS Middleware
- Compression middleware like gzip, deflate
- Recover from Panic/Err Middleware   (depends on Language/Framework)


## Logging Attribute

### Both (Incoming and outgoing)
1. RequestID
2. client ip
3. client pkg
4. client version
5. queryparams  (if has token or some sensitive infos, redact them)
6. request method
7. request uri
8. user agent

### Incoming
9. If needed request body, else redacted(for sensitive and huge payloads)

### Outgoing

9. LatencyTime
10. LatencyTime in human Format
11. Response status code
12. User ID from the request header (X-Auth-User-ID)


## CORS 
### Steps 
1. A preflight request uses the method OPTIONS, no body and three headers. 'Access-Control-Request-Method', 'Access-Control-Request-Headers', 'Origin'
2. If server agrees, respond with empty body, 200 status and headers. 
    - **Access-Control-Allow-Origin** must be either * or Origin from request.
    - **Access-Control-Allow-Methods** must have allowed method
    - **Access-Control-Allow-Headers** must have a list of allowed headers
    - Additionally, **Access-Control-Max-Age** may specify a number of seconds to cache the permissions.  So the browser 
    won’t have to send a preflight for subsequent requests that satisfy given permissions. Default:5s, FireFox:24h, Chromium:2h
3. if your API requires credentials using (`Access-Control-Allow-Credentials`), avoid the wildcard `*` for `Access-Control-Allow-Origin` 
    and any of the response allow headers, instead dynamically set the value of origin from the Reqeust header


- Browser always add the **Origin** header, which contains exactly the origin (domain/protocol/port), without a path
- by default it only allows Safe headers from the response to be accessed by Javascript
- to grant javascript access to any other headers, server must send the **Access-Control-Expose-Headers** (API-Key, X-Request-ID) 


### Safe Headers
- Cache-Control
- Content-Language
- Content-Length
- Content-Type
- Expires
- Last-Modified
- Pragma


## Rate Limiting

### Based on client IP
Many CDN and Cloud providers add a custom header to define the client IP. Like for example, this non exhaustive list:

- `Fastly-Client-IP` from Fastly
- `CF-Connecting-IP` from Cloudflare
- `X-Azure-ClientIP` from Azure

### Based on userID/token






## Email Service (Zoho)

### What is ISP? what is ESP?
ISP - Inbox service Provider
ESP - Email service Provider

ESP created specifically to fulfill email marketing needs that usual mailbox providers can’t sustain, allowing you to send email campaigns in bulk

Benefits of ESP:
- sending large volumes of emails;
- segmenting email list according to your preferences;
- creating visually appealing emails with ESP-provided tools;
- tracking campaign performance.




