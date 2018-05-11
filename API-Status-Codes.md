There are 5 levels of HTTP status codes. (100-500)
Level 1 is currently unused by APIs. Level 3 is used for things that require further action, such as a redirect.
As the focus here is the responses you'll most commonly see while working on an API, we'll ignore these. (To see the full list of HTTP Status Codes, check out the [[Wikipedia|https://en.wikipedia.org/wiki/List_of_HTTP_status_codes]] page.

* 2XX Success
  * 200 - OK: Standard response for successful HTTP requests.
  * 201 - Created: Successful request resulting in the creation of a new resource.
  * 204 - No Content: Successful request that has no return value. (E.G. A Delete request)

* 4XX Client Error
  * 400 - Bad Request: The request sent to the consumer is malformed. (E.G. the json sent can't be parsed)
  * 401 - Unauthorized: No, or invalid, authorization credentials were provided.
  * 403 - Forbidden: Authentication succeeded, but the authenticated user does not have access to the requested resource.
  * 404 - Not Found: The requested resource doesn't exist.
  * 409 - Conflict: (E.G. An edit conflict between two simultaneous updates)

* 5XX Server Error
  * 500 - Internal Server Error: The bane of clients everywhere. This means that the server made a mistake and the client can do nothing but try again later.