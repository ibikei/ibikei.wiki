# ibikei Extensions
Introduced in Ibikei 0.3.1

## Intro

:warning: By sourcing/importing extensions, you agree that you are at SOLE responsibility of what happens when you import the code of it and know that if you don't look through it thoroughly, it might put your data at risk. kevadesu, nek0zyx, soyRaíz1, Icycoide and any other name that this project has been contributed to as (and person that has contributed to this) are NOT responsible for any damages that occur from running an extension.

So...you decide that the current version of ibikei just...doesn't provide enough. You want a way to build your IBK-Lang code into Markdown instead of HTML (for some reason), or add keywords for XML compatibility (...why?). Well, search no further, because Ibikei 0.3.1 comes with support for...*drumroll*... ".ibke" files!

.ibke files are different from .ibkx or .ibkxs. They stand for "**Ib**i**k**ei **E**xtension".

The format for .ibke is nothing other than Bash syntax. You'll need to know how to define functions and do redirections.

In the .ibke files, it's cool if you need to export some variables, but as an IMPORTANT PRACTICE of the recommendations, ONLY DEFINE FUNCTIONS. DO NOT WRITE ANYTHING THAT WILL TRIGGER CODE EXECUTION ON SOURCING!

## Making

If you want to make an extension that **adds keywords**, set a shebang in the file, preferably to sh or bash,
```bash
1 #!/bin/bash
```

then write a function:

```bash
2 function year() { # Define function
3     printf "<year>%s</year>\n" "$1" > $IBK_OUT # Take the argument and put it between tags, then write to target
4 }
```

expect multiple arguments:

```bash
2 function year() { # Define function
3     printf "<year %s>%s</year>\n" "$1" "$2" > $IBK_OUT # Take the arguments and put it between tags and inside of the tag, then write to target
4 }
```

Instead you want to modify the function of the existing keywords?

```bash
2 function heading1() { # Re-define function
3     printf "# %s\n" "$1" > $IBK_OUT # Take the argument and put it as a Markdown heading after a hashtag, then write to target
4 }
```

## Loading
Want to load the extension? You can either:

1. Run ibikei as the following:
```bash
IBK_EXT="/path/to/extension.ibke" ibikei.sh input.ibkx output.html
```

2. or load the extension inside of the .ibkx if in a folder
```bash
source "/path/to/extension.ibke"
```