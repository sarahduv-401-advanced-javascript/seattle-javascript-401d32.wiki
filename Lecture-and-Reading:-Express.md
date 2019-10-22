# Express

### Middleware
* This is something that has access to not only the request but also the response that needs to be provided. In addition, it will have access to any other middleware needed to complete the request-response cycle.

### Example
* This example shows a middleware function mounted on the /user/:id path. The function is executed for any type of HTTP request on the /user/:id path.

> `app.use('/user/:id', function (req, res, next) {`
>   `console.log('Request Type:', req.method)`
>   `next()`
> `})`

