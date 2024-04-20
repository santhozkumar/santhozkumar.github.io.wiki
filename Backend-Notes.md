## Common Middlewares

- RequestID Generation Middleware
- Request Logging Middleware
- CORS Middleware
- Compression middleware like gzip, deflate
- Recover ffrom Panic/Err Middleware


## Logging Attributes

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
