# IBK-Lang 0.3
Simple markup language. Technically a superset of Bash.

## Syntax

Very simple. Indentation is optional. Example:

```
init
meta
    meta.title "testing"
meta.end
content
    heading1 "Hello"
    paragraph "Haii :3"
    hyperlink "href=google.com" "Click here to go to google"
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

IMPORTANT: Please remember to specify the arguments after the keywords in quotes, as Ibikei will sometimes take anything as a separate argument, repeating the same tag.

### :x: Don't do this:

```
heading1 Testing Ibikei
```

This compiles to

```html
<h1>Testing</h1><h1>Ibikei</h1>
```

### :white_check_mark: Instead, do this:

```
heading1 "Testing Ibikei"
```

This compiles to

```html
<h1>Testing Ibikei</h1>
```

## Keywords

### ``init``
HTML equivalent tag: ``<!DOCTYPE html>``

Accepts arguments?: No

Description: Is at the start of an .ibkx document. If the .ibkx file does NOT start with this, the content in the .ibkx file will ADD to the page, instead of overwriting the target .html with new changes, as it normally should.

Performs as: Overwrites target file with "`<!DOCTYPE html>`"

### ``meta``
HTML equivalent tag: ``<head>``

Accepts arguments?: No

Description: This is the start of the section that defines how the page should behave. Pretty much a container for data, according to W3Schools (Includes page title, external links or references, additional meta and more)

Performs as: Writes "`<head>`" to file

### ``meta.end``
HTML equivalent tag: ``</head>``

Accepts arguments?: No

Description: This ends the ``meta`` keyword. This is REQUIRED if you have a meta keyword, otherwise, while ibikei will not output anything if this is missing, your HTML MIGHT get messed up.

Performs as: Writes "`</head>`" to file

### ``meta.link``
HTML equivalent tag: ``<link (arguments)>``

Accepts arguments?: Yes, 1

Description: This is the start of the section that defines how the page should behave. (Includes page title, external links or references, additional meta)

Performs as: Writes "`<link (arguments)>`" to file, with (arguments) being what comes after

### ``meta.m``
HTML equivalent tag: ``<meta (arguments)>``

Accepts arguments?: Yes, 1

Description: This is the start of the section that defines how the page should behave. (Includes page title, external links or references, additional meta)

Performs as: Writes "`<meta (arguments)>`" to file, with (arguments) being what comes after

### ``meta.title``
HTML equivalent tag: ``<title>(arguments)</title>``

Accepts arguments?: Yes, 1

Description: Sets the title of the file

Performs as: Writes "`<title>(arguments)</title>`" to file, with (arguments) being what comes after

### ``css``
HTML equivalent tag: ``<link rel=stylesheet href=(argument)>``

Accepts arguments?: Yes, 1

Description: Loads a .css stylesheet

Performs as: Writes "`<link rel=stylesheet href=(argument)>`" to file, with (arguments) being what comes inside of it.

### ``content``
HTML equivalent tag: ``<body>``

Accepts arguments?: No

### ``content.end``
HTML equivalent tag: ``</body>``

Accepts arguments?: No

### ``heading(1-6)``
HTML equivalent tag: ``<h(1-6)>(argument)</h(1-6)>``

Accepts arguments?: Yes, 1

### ``paragraph``
HTML equivalent tag: ``<p>(argument)</p>``

Accepts arguments?: Yes, 1

### ``container``
HTML equivalent tag: ``<div (argument)>``

Accepts arguments?: Optional, 1

:warning: ``con`` works as an alias for ``container`` but is confusing for newcomers, so it might be confused with ``content``. Use of ``container`` is advised 

### ``container.end``
HTML equivalent tag: ``</div>``

Accepts arguments?: No

:warning: ``con`` works as an alias for ``container`` but is confusing for newcomers, so it might be confused with ``content``. Use of ``container`` is advised

### ``center``
HTML equivalent tag: ``<center>``

Accepts arguments?: No

### ``center.end``
HTML equivalent tag: ``</center>``

Accepts arguments?: No

### ``hyperlink``/``hlink``
HTML equivalent tag: ``<a (argument1)>(argument2)</a>``

Accepts arguments?: Yes, 2

Syntax: hyperlink "(attributes)" "(text)"

Also Syntax: hlink "(attributes)" "(text)"

:warning: ``hlink`` will still be supported, but for more code clarity (which is one of the points of IBK-Lang), use of ``hyperlink`` is advised 

### ``code``
HTML equivalent tag: ``<code>(argument)</code>``

Accepts arguments?: Yes, 1

### ``t``
HTML equivalent tag: ``(argument)``

Accepts arguments?: Yes, 1

Note: This is for when you just want to put in pure text in the target HTML file. Without this tag, you may trigger arbitrary code execution on accident. This is, although, planned to be fixed in the future 

### ``textbox``
HTML equivalent tag: ``<input (argument)>``

Accepts arguments?: Yes, 1

### ``html``
HTML equivalent tag: ``<html (argument)>``

Accepts arguments?: Yes, 1

### ``html.end``
HTML equivalent tag: ``</html>``

Accepts arguments?: No