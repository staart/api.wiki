Staart sends some response errors which Express.js doesn't by default. These are for protections and analytics.

This is an example of the headers in a response:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-DNS-Prefetch-Control: off
X-Download-Options: noopen
X-Frame-Options: SAMEORIGIN
X-Response-Time: 19.493ms
X-XSS-Protection: 1; mode=block
```

## Headers

### `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`

This header is used to be eligible for the HTTP Strict Transport Security (HSTS) preload list. It tells the browser to always use HTTPS.

### `X-Content-Type-Options: nosniff`

Example

### `X-DNS-Prefetch-Control: off`

Example

### `X-Download-Options: noopen`

Example

### `X-Frame-Options: SAMEORIGIN`

Example

### `X-Response-Time: 19.493ms`

Example

### `X-XSS-Protection: 1; mode=block`

Example
