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
## filePattern:
The file (resolve) pattern

**Default:** `${file}.${extension}`

The variable names in the file pattern **must** match the variable
names in the view pattern.
 
**Example:**
```yml
filePattern: /public/${folder}/${file}.${extension}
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
## extension
Default file extension (same as using default value in pattern)

**Default:** `empty.`

**Example:**
```yml
extension: html
```

## extensionRewrite
This option allows requests to a certain file extension to be mapped to another extension
when resolving the file

**Default:** `empty.`

**Example:**
```yml
extensionRewrite:
  html: vm
```

# Example setup
```yml
views:
  std:
    filter: '[file=index].[extension=html]'
    options:
      filePattern: ${file}.${extension}
      folder: ./public
      excludeExtensions:
      - txt
    type: std
```

Will look for files in ./public, extension isn't required (will default to html files).

Example valid requests: `/index.html`, `/index`, `/index.css`