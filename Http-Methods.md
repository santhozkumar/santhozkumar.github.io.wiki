# 3xx Redirection Messages 

## 301 - Moved Permanently, 308 - Permanent Redirect
- browser redirects to the new URL and search engines update their links to the resource.  
- Use 301 code only as a response for `GET` and `HEAD` methods.   
- Use the 308 code for `POST` methods, as method change is explicity prohibited 
## 302 - Found, 307 - Temporary Redirect
- browser redirects to this page but search engines don't update their links to the resource (in 'SEO-speak', it is said that the 'link-juice' is not sent to the new URL)
- Use 302 code only as a response for `GET` and `HEAD` methods. 
- 307 guarantees that the method and the body will not be changed when the redirected request is made
## 303 - See other
- you want the method used to be changed to `GET`.
- This is useful when you want to give a response to a `PUT` method that is not the uploaded resource but a confirmation message such as: 'you successfully uploaded XYZ'
