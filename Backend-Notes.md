## HTTP/2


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


## Rate Limiting

### Based on client IP
Many CDN and Cloud providers add a custom header to define the client IP. Like for example, this non exhaustive list:

- `Fastly-Client-IP` from Fastly
- `CF-Connecting-IP` from Cloudflare
- `X-Azure-ClientIP` from Azure

### Based on userID/token
