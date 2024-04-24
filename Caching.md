# HTTP-Cache
1. Web.Dev [http-cache](https://web.dev/articles/http-cache)
2. MDN's [HTTP Caching](https://developer.mozilla.org/docs/Web/HTTP/Caching) article for a more in-depth conceptual overview
3. Some blog [here](https://simonhearne.com/2022/caching-header-best-practices/#comments)

- [Cache-Control](https://developer.mozilla.org/docs/Web/HTTP/Headers/Cache-Control#Browser_compatibility)
- [ETag](https://developer.mozilla.org/docs/Web/HTTP/Headers/ETag#Browser_compatibility)
- [Last-Modified](https://developer.mozilla.org/docs/Web/HTTP/Headers/Last-Modified#Browser_compatibility)

## Hueristic Caching


> HTTP/1.1 200 OK  
> Content-Type: text/html  
> Content-Length: 1024  
> Date: Tue, 22 Feb 2022 22:22:22 GMT  
> Last-Modified: Tue, 22 Feb 2021 22:22:22 GMT  

in the above response, the resource seems to be last modified an year ago, so   
the client stores and reuses this response for a while. how long to reuse is upto the   
implementation but the spec recommends 10% of the time after storing  

Heuristic caching is a workaround that came before Cache-Control support became widely adopted, and basically all responses should explicitly specify a Cache-Control header


### Long-lived caching for versioned URLs  
When responding to requests for URLs that contain "[fingerprint](https://en.wikipedia.org/wiki/Fingerprint_(computing))" or versioning information, and whose contents are never meant to change, add Cache-Control: max-age=31536000 to your responses.  
Build tools like webpack can [automate the process](https://webpack.js.org/guides/caching/#output-filenames) of assigning hash fingerprints to your asset URLs.  

https://web.dev/articles/http-cache#flowchart

![Appendix: Cache-Control flowchart](https://web.dev/static/articles/http-cache/image/flowchart-8943547beafd6_1440.png)

[Appendix: Cache-Control examples](https://web.dev/articles/http-cache#examples).  
Cache-Control value | Explanation
-- | --
max-age=86400 | The response can be cached by browsers and intermediary caches for up to 1 day (60 seconds x 60 minutes x 24 hours).
private, max-age=600 | The response can be cached by the browser (but not intermediary caches) for up to 10 minutes (60 seconds x 10 minutes).
public, max-age=31536000 | The response can be stored by any cache for 1 year.
no-store | The response is not allowed to be cached and must be fetched in full on every request.



# Back/Forward Cache
1. Chrome for developers [Page Lifecycle API](https://developer.chrome.com/articles/page-lifecycle-api/)
2. web.dev [Back/Forward Cache](https://web.dev/articles/bfcache)
