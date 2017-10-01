# Description
This view will only serve CSS files

# Handle name
**css**

# Options
## folder
The folder the server will look for files in.

**Default:** `/assets/css`

**Example:**
```yml
folder: ./public
```

# Example setup
```yml
csstest:
  type: css
  filter: csstest/[file][extension]
  options:
    folder: ./csstest
```

Will look for files in ./csstest, extension isn't required (will default to css files).

Example of valid requests: `/csstest/index.css`, `/csstest/test`