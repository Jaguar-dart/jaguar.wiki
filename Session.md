# SessionManager

`SessionManager` is responsible for:

1. Parsing session identifier/information from the HTTP request
2. Writing session identifier/information to HTTP response
3. Loading session data from session store

`SessionManager` is responsible for parsing, loading and updating session information from http request and session store. After the session is parsed (usually done through SessionInterceptor), the session information can be accessed using String getInValue(String key) method.

Example
Lets use a small example using CookieSessionManager to get familar with jaguar_session package. We use BasicAuth and UserAuthroriser interceptors from jaguar_auth package for authentication and authorisation.