# Description
This view will generate the response from files, found in a configurable folder. It will serve the following types:
- Images (PNG, ICO, GIF, JPG/JPEG)
- HTML
- CSS & LESS
- JavaScript
- ZIP
- TXT
- PDF

# Handle name
**std**

# Options
## defaultFile
The default file the view will look for (excluding extension).

**Default:** `index`

**Example:**
```yml
defaultFile: index
``` 
## defaultExtension
The default file extension that the server will search for.

**Default:** `html`

**Example:**
```yml
defaultExtension: html
``` 

## folder
The folder the server will look for files in.

**Default:** `std`

**Example:**
```yml
folder: ./public
```

## excludeExtensions
A list of file extensions that won't be served.

**Default:** `empty.`

**Example:**
```yml
excludeExtensions:
- txt
```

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
    filter: '[file][extension]'
    options:
      folder: ./public
      defaultFile: index
      excludeExtensions:
      - txt
      defaultExtension: html
    type: std
```

Will look for files in ./public, extension isn't required (will default to html files).

Example valid requests: `/index.html`, `/index`, `/index.css`