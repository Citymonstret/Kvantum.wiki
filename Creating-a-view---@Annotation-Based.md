```java
// Scan the file for views
try
{
    StaticViewManager.generate( yourClassInstance );
} catch ( final Exception e )
{
    e.printStackTrace();
}


// Declare a view
@ViewMatcher( filter = "random/uuid/", cache = false, name = "randomUUID" )
public Response randomUUID(final Request request)
{
    return new Response().setContent( "<h1>" + UUID.randomUUID() + "</h1>" );
}

// OR
@ViewMatcher( filter = "random/uuid/", cache = false, name = "randomUUID" )
public void randomUUID(final Request request, final Response response)
{
    response.setContent( "<h1>" + UUID.randomUUID() + "</h1>" );
}
```

The `filter` string uses the format outlined in [this](https://github.com/IntellectualSites/IntellectualServer/wiki/filters) wiki page. `cache` is a boolean that determines if the view response will be stored in the server cache. `name` is a unique name that will only be used internally. 