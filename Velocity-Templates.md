# Templates
IntellectualServer supports Apache Velocity templates by default.

## Configure
In `.iserver/config/server.yml` edit
```yml
templates:
  engine: !!com.github.intellectualsites.iserver.api.config.CoreConfig$TemplatingEngine 'VELOCITY'
```

## Configure views
It is possible to render Velocity templates using the built in views. It is recommended to use
either the HTML or Standard view when dealing with Velocity.

### Caching
It is required to explicitly turn off caching for the view when rendering Velocity templates. It is still
possible to allow for file caching, however. This means that the template is stored in the cache, whilst
the response isn't (as it is pseudo-dynamic). This can be done by adding a view option: 
```yml
cacheApplicable: false
```

### extensionRewrite
It is possible to match .html requests to .vm using the `extensionRewrite` view option. This is useful when
using the default view, and allowing for the extension variable. An example of this is:
```yml
extensionRewrite:
  html: vm
```
### filePattern
It is also possible to direct request to .vm files directly, by using a filePattern:
```yml
filePattern: ${file}.vm
```

## Examples:
### HTML View
```yml
views:
  index:
    filter: '[file=index].html'
    options:
      filePattern: ${file}.vm
      folder: ./public
      cacheApplicable: false
    type: html
```
### Standard View
```yml
views:
  std:
    filter: '[file=index].[extension=html]'
    options:
      filePattern: ${file}.${extension}
      folder: ./public
      excludeExtensions:
      - txt
      extensionRewrite:
        html: vm
    type: std
```