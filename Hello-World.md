# Hello... world?

What would a wiki be, without a 'Hello World!' example? Rhetorical questions aside, this is how you achieve the outputting of such marvelous text in IntellectualServer:

First you'll need to add IntellectualServer as a dependency to your project. We recommend using either Gradle or Maven, but it's entirely up to you.
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.IntellectualSites</groupId>
    <artifactId>IntellectualServer</artifactId>
    <version>x.y.z</version>
</dependency>
```
Then you'll need to create your own launcher class. Everything after that point depends on your needs.
```java
package your.package;

import com.plotsquared.iserver.DefaultLogWrapper;
import com.plotsquared.iserver.IntellectualServerMain;
import com.plotsquared.iserver.api.core.IntellectualServer;
import com.plotsquared.iserver.api.util.RequestManager;

import java.io.File;
import java.util.Optional;

public class HelloWorld
{

    public static void main(final String[] args)
    {
        final Optional<IntellectualServer> serverOptional = IntellectualServerMain.create(
                /* standalone application? */ true,
                /* working folder */ new File( "./HelloWorld" ),
                /* log manager */ new DefaultLogWrapper(),
                /* request router */ new RequestManager()
        );
        if ( !serverOptional.isPresent() )
        {
            System.out.println( "Failed to start the server... Check terminal for information!" );
            System.exit( -1 );
        }
        else
        {
            final IntellectualServer server = serverOptional.get();
            server.createSimpleRequestHandler( "[file]", (request, response) -> response.setContent( "Hello World!" ) );
            server.start();
        }
    }

}
```
[Link to source file](https://github.com/IntellectualSites/IntellectualServer/blob/master/examples/HelloWorld.java)

This is just one of the methods you can use to generate a response via code. There is also an annotation-based system, and a OOP approach if that's more your style. We have tried to make the whole system as unlimited as possible, to suit every programmer and their preferred coding styles.   