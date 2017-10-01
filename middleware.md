Middleware is a class responsible for filtering out, and acting on requests, before they are handled by the appropriate views. They can be used to redirect non-authenticated users, or make sure that a requested user exists in a database.

Middleware is lined up in a sort of chain, by using a special queue. If a middleware breaks the que, the request is not served by the view ( Middleware can redirect requests to other views without continuing the chain ).That means that all middleware will need to pass on a request for it to be served, and that they are meant to act independently of each other (this is especially important, as they are meant to be enabled/disabled as needed).

# Creation
You just have to extend [`com.github.intellectualsites.iserver.api.views.requesthandler.Middleware`](https://github.com/IntellectualSites/IntellectualServer/blob/master/ServerAPI/src/main/java/com/github/intellectualsites/iserver/api/views/requesthandler/Middleware.java)
Your class must have a public no-args constructor.

```java
public class ExampleMiddleware extends Middleware
{

   @Override
   public void handle(Request request, MiddlewareQueue queue)
   {
      if ( Foo.bar( request) )
      {
         // Here we choose to break the chain, and redirect to another view
         request.internalRedirect( "other/path" );
      } else 
      {  
         // This passes the request to the rest of the middleware chain
         queue.handle( request );
      }
   }
}
```

# Registration
You can register your Middleware class to a RequestHandler (such as SimpleRequestHandler or View) by doing:
```java
requestHandler.getMiddlewareQueuePopulator().add( ExampleMiddleware.class );
```

Or add it to your `@ViewMatcher` like this:
```java
@ViewMatcher(filter = "user/<username>", cache = false, name = "User", middlewares = { UserMiddleware.class } )
```

# Redirects
Middlewares can redirect a request to another view
```java
@Override
public void handle(final Request request, final MiddlewareQueue queue)
{
  request.internalRedirect("new/request/query");
}
```

# Change response generator
RequestHandlers have a special system called `Alternate outcomes`, which means that they can specify other methods than the ordinary handling methods. Your Middleware can tell IntellectualServer to use one of those methods.
```java
// Inside your RequestHandler constructor
registerAlternateOutcome( "identifier", "methodName" );

// Method declaration
public void methodName(Request request, Response response)
{
  // Handle the request
}

// Your Middleware
@Override
public void handle(Request request, MiddlewareQueue queue)
{
  request.useAlternateOutcome( "methodName" );
  queue.handle( request );
}

```

# Example(s)
[**AuthenticationRequiredMiddleware**](https://github.com/IntellectualSites/IntellectualServer/blob/master/ServerAPI/src/main/java/com/github/intellectualsites/iserver/api/views/requesthandler/AuthenticationRequiredMiddleware.java)

[**DebugMiddleWare**](https://github.com/IntellectualSites/IntellectualServer/blob/master/ServerAPI/src/main/java/com/github/intellectualsites/iserver/api/views/requesthandler/DebugMiddleware.java)