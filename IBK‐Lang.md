# IBK-Lang
Simple markup language. Technically a superset of Bash.

## Syntax

Very simple. Indentation is optional. Example:

```
init
meta
    page.title "testing"
meta.end
content
    heading1 "Hello"
    paragraph "Haii :3"
    hlink "href=google.com" "Click here to go to google"
content.end
```
This compiles to:
```html
<!DOCTYPE html>
<head>
<title>testing</title>
</head>
<body>
<h1>Hello</h1>
<p>Haii :3</p>
<a href=google.com>Click here to go to google</a>
</body>
```