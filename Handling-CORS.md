Cross-Origin Resource Sharing (CORS) is an HTTP-header based mechanism that allows a server to indicate any other origins (domain, scheme, or port) than its own from which a browser should permit loading of resources. Below is the method I use to handle the error when getting CORS issue. 

### Project
Despite .NET Framework provides a package to manage the CORS issue, sometimes I still can't fix the problem even though I've installed all the dependencies and add the middleware. My solution is make another `class` (I recommend you to put this class inside Helpers folder) and just directly inject all the HTTP CORS header using `httpContext.Response.Headers`.

```c-sharp
    public class CorsMiddleware
    {
        private readonly RequestDelegate _next;


        public CorsMiddleware(RequestDelegate next)
        {
            _next = next;
        }


        public Task Invoke(HttpContext httpContext)
        {
            httpContext.Response.Headers.Add("Access-Control-Allow-Origin", "*");
            httpContext.Response.Headers.Add("Access-Control-Allow-Credentials", "true");
            httpContext.Response.Headers.Add("Access-Control-Allow-Headers", "Content-Type, X-CSRF-Token, X-Requested-With, Accept, Accept-Version, Content-Length, Content-MD5, Date, X-Api-Version, X-File-Name");
            httpContext.Response.Headers.Add("Access-Control-Allow-Methods", "POST,GET,PUT,PATCH,DELETE,OPTIONS");
            return _next(httpContext);
        }
    }
```
Also, add a static class separate from public class above. You need this class to inject the middleware inside startup class.

```
    public static class CorsMiddlewareExtensions
    {
        public static IApplicationBuilder UseCorsMiddleware(this IApplicationBuilder builder)
        {
            return builder.UseMiddleware<CorsMiddleware>();
        }
    }
```

You have to call the middleware inside `startup.cs` using: `app.UseCorsMiddleware();`

### Azure

In azure app service configuration, add some origins that should be allowed to make cross-origin calls. In my case, I like to allow all using `*`, like this:

![CORS](https://github.com/jerichosiahaya/StudentEnrollmentMicroservices/blob/main/assets/cors.jpg)