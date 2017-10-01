# Description
This view will only serve JavaScript files

# Handle name
**javascript**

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
jstest:
  type: javascript
  filter: jstest/[file][extension]
  options:
    folder: ./jstest
```

Will look for files in ./jstest, extension isn't required (will default to js files).

Example of valid requests: `/jstest/index.js`, `/jstest/test`