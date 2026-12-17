## Definition

**Whenever a client (browser or frontend application) sends a request to a server, the server sends back a response.**

The response contains a status code that tells us what happened to the request.

Think of it like this:

1. Client asks the server for something.
2. Server receives the request.
3. Server processes the request.
4. Server sends a response with a status code.

| Category | Meaning | Description |
|---|---|---|
| 1xx | Informational | Request received; processing continues. |
| 2xx | Success | Request was successfully received, understood, and accepted. |
| 3xx | Redirection | Further action is required, usually to another URL. |
| 4xx | Client Error | Something is wrong with the client's request. |
| 5xx | Server Error | The server failed to complete a valid request. |

**Important:** ⭐ marks commonly used status codes.

---

## 1xx – Informational

| Code | Status Name | Definition |
|---|---|---|
| 100 | Continue | The server has received the initial request and the client can continue sending it. |
| 101 | Switching Protocols | The server agrees to switch to another communication protocol. |
| 102 | Processing | The server has received the request but is still processing it. |
| 103 | Early Hints | The server sends preliminary information before the final response. |

## 2xx – Success

| Code | Status Name | Definition |
|---|---|---|
| ⭐ **200** | **OK** | The request was successful. Commonly used for fetching or updating data. |
| ⭐ **201** | **Created** | A new resource was successfully created. Commonly used after registration or creating a record. |
| 202 | Accepted | The request was accepted for processing, but processing is not yet complete. |
| 203 | Non-Authoritative Information | The response contains information modified by an intermediary. |
| ⭐ **204** | **No Content** | The request was successful, but there is no response body to return. |
| 205 | Reset Content | The request was successful; the client should reset the current view or form. |
| 206 | Partial Content | The server returns only part of the requested resource. |

## 3xx – Redirection

| Code | Status Name | Definition |
|---|---|---|
| 300 | Multiple Choices | Multiple possible responses are available for the requested resource. |
| ⭐ **301** | **Moved Permanently** | The resource has permanently moved to a new URL. |
| ⭐ **302** | **Found** | The resource is temporarily available at another URL. |
| 303 | See Other | The client should retrieve the resource from another URL using GET. |
| 304 | Not Modified | The resource has not changed, so the client can use its cached version. |
| 307 | Temporary Redirect | The resource is temporarily available at another URL; the request method must remain unchanged. |
| 308 | Permanent Redirect | The resource has permanently moved; the request method must remain unchanged. |

## 4xx – Client Error

| Code | Status Name | Definition |
|---|---|---|
| ⭐ **400** | **Bad Request** | The server cannot process the request because the client sent invalid or incorrect data. |
| ⭐ **401** | **Unauthorized** | Authentication is required or the provided authentication credentials are invalid. |
| ⭐ **403** | **Forbidden** | The client does not have permission to access the resource. |
| ⭐ **404** | **Not Found** | The requested resource or URL does not exist on the server. |
| 405 | Method Not Allowed | The HTTP method is not supported for the requested resource. |
| 406 | Not Acceptable | The server cannot provide a response matching the formats accepted by the client. |
| 408 | Request Timeout | The server timed out while waiting for the client's request. |
| 409 | Conflict | The request conflicts with the current state of the resource. |
| 410 | Gone | The requested resource is no longer available and will not return. |
| 413 | Content Too Large | The request body is larger than the server allows. |
| 415 | Unsupported Media Type | The server does not support the format of the request data. |
| 422 | Unprocessable Content | The request format is valid, but the server cannot process its instructions. |
| 429 | Too Many Requests | The client has sent too many requests in a given period. |

## 5xx – Server Error

| Code | Status Name | Definition |
|---|---|---|
| ⭐ **500** | **Internal Server Error** | An unexpected error occurred on the server while processing the request. |
| ⭐ **501** | **Not Implemented** | The server does not support the functionality required to process the request. |
| ⭐ **502** | **Bad Gateway** | A gateway or proxy server received an invalid response from an upstream server. |
| ⭐ **503** | **Service Unavailable** | The server is temporarily unable to handle requests, often due to maintenance or overload. |
| ⭐ **504** | **Gateway Timeout** | A gateway or proxy server did not receive a timely response from an upstream server. |
| 505 | HTTP Version Not Supported | The server does not support the HTTP version used in the request. |

---

## Important Differences

| Status Codes | Difference |
|---|---|
| 200 vs 201 | 200 = Request successful; 201 = New resource created. |
| 200 vs 204 | 200 = Successful response, usually with content; 204 = Successful response without content. |
| 301 vs 302 | 301 = Permanent redirect; 302 = Temporary redirect. |
| 400 vs 422 | 400 = Invalid or malformed request; 422 = Valid request format, but instructions cannot be processed. |
| 401 vs 403 | 401 = Authentication is missing or invalid; 403 = Access is not permitted. |
| 404 vs 410 | 404 = Resource not found; 410 = Resource is permanently gone. |
| 500 vs 502 | 500 = Error within the server; 502 = Invalid response from an upstream server. |
| 502 vs 504 | 502 = Invalid upstream response; 504 = Upstream response timed out. |

## Common HTTP Status Codes in MERN Stack

| Status Code | Common Usage | Example |
|---|---|---|
| ⭐ **200** | Successful GET or update request | Fetch user profile. |
| ⭐ **201** | Successful POST request | Create a new user account. |
| ⭐ **204** | Successful DELETE request without response data | Delete a user record. |
| ⭐ **400** | Invalid input data | Required field is missing. |
| ⭐ **401** | Authentication failure | Missing or invalid JWT token. |
| ⭐ **403** | Permission denied | Normal user tries to access an admin-only route. |
| ⭐ **404** | Resource or route not found | Requested user ID does not exist. |
| ⭐ **409** | Resource conflict | Email address is already registered. |
| ⭐ **422** | Validation failure | Input values fail application validation. |
| ⭐ **429** | Too many requests | User exceeds the API rate limit. |
| ⭐ **500** | Unexpected backend error | Unhandled error in an Express route. |
| ⭐ **503** | Backend temporarily unavailable | API service is under maintenance. |

## Quick Revision

| Category | Remember |
|---|---|
| 1xx | Information |
| 2xx | Success |
| 3xx | Redirect |
| 4xx | Client-side error |
| 5xx | Server-side error |

### Most Important Codes to Remember

| Code | Meaning |
|---|---|
| **200** | OK |
| **201** | Created |
| **204** | No Content |
| **301** | Moved Permanently |
| **302** | Found |
| **400** | Bad Request |
| **401** | Unauthorized |
| **403** | Forbidden |
| **404** | Not Found |
| **409** | Conflict |
| **422** | Unprocessable Content |
| **429** | Too Many Requests |
| **500** | Internal Server Error |
| **502** | Bad Gateway |
| **503** | Service Unavailable |
| **504** | Gateway Timeout |
Hello