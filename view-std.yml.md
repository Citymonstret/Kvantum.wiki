# Description
This view will generate the response from files, found in a configurable folder. It will serve the following types:
- Images (PNG, ICO, GIF, JPG/JPEG)
- HTML
- CSS & LESS
- JavaScript

# Handle name
**std**

# Options
## defaultExt
The default file extension that the server will search for. If this isn't set, it will default to `html`

## folder
The folder the server will look for files in. Will default to `std/`

# Filter Layout
## file
**Required:** true

**Description:** file name

## extension
**Required:** false

**Description:** file extension

# Example setup
```yml
views:
  std:
    filter: <file>[extension]
    options:
      folder: ./public
    type: std
```

Will look for files in ./public, extension isn't required (will default to html files).

Example valid requests: `/index.html`, `/index`, `/index.css`