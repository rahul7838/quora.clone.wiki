HTTP Response Structure


1. Status Line


2. Headers


3. Empty Line


Response Body (optional)


Common HTTP Response Headers


General Headers


Date: Current date and time


Connection: Type of connection (keep-alive, close)


Cache-Control: Directives for caching mechanisms


Transfer-Encoding: Type of encoding used


Response Headers


Server: Information about the server software


Content-Type: Type of the returned content (e.g., text/html, application/json)


Content-Length: Length of the response body in bytes


Location: Used for redirections


Access-Control-Allow-Origin: CORS (Cross-Origin Resource Sharing) settings


Set-Cookie: Sets cookies in the browser


Security Headers


Strict-Transport-Security: Forces HTTPS connections


X-Content-Type-Options: Prevents MIME type sniffing


X-Frame-Options: Controls if the page can be embedded in frames


Content-Security-Policy: Defines content sources that browser can load


X-XSS-Protection: Cross-site scripting filter


HTTP/1.1 200 OK
Date: Mon, 25 Mar 2024 12:00:00 GMT
Server: Apache/2.4.41 (Ubuntu)
Content-Type: application/json
Content-Length: 234
Cache-Control: no-cache
Access-Control-Allow-Origin: *

{
    "message": "Success",
    "data": {
        "id": 123,
        "name": "Example"
    }
}


Important Status Code Categories


1xx: Informational


2xx: Success


3xx: Redirection


4xx: Client Error


5xx: Server Error


The headers you'll commonly work with depend on your specific use case, but Content-Type, Content-Length, Cache-Control, and security headers are among the most important ones to understand.
