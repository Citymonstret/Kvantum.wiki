# Description
This view will only serve HTML files

# Handle name
**html**

# Options
## folder
The folder the server will look for files in.

**Default:** `std`

**Example:**
```yml
folder: ./public
```

# Example setup
```yml
htmltest:
  type: html
  filter: htmltest/[file][extension]
  options:
    folder: ./htmltest
```

Will look for files in ./htmltest, extension isn't required (will default to html files).

Example of valid requests: `/htmltest/index.html`, `/htmltest/test`