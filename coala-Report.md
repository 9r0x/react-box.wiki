# Initial findings

https://travis-ci.org/Grox-Ni/react-box

https://clbin.com/0V1NJ

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .svg | XMLBear, LineLengthBear
| .js    | JSComplexityBear, JSHintBear
| .html  | BootLintBear, LineLengthBear, HTMLLintBear
| .json   | JSONFormatBear, LineLengthBear
| .css  | CSSLintBear
| .yml | YAMLLintBear, LineLengthBear
| .md | MarkdownBear, LineLengthBear

Which file types are not supported?
- eot
- ico
- idx
- png
- sample
- sol
- ttf
- txt
- woff
- woff2

Which file types had errors? 

All types mentioned above

## Errors
https://ghostbin.com/paste/pptf4

# Manual lint removal results

https://travis-ci.org/Grox-Ni/react-box

https://github.com/Grox-Ni/react-box/commit/5aed0d7b6bb230f56c005b7fb432136344e9943a

Status: Green

## File types

Which file types did you succeed to lint (clean)?

- .html (omitted as it is auto-generated template)
- .json (omitted as it is auto-generated)
- .md (MarkdownBear is naughty)
- .yml

Which file types still have errors?

**None**

Which bears still report errors?

**None**

## Analysis

coala is effective to lint all types of files, especially in CI
However, some bears need to improve, such as ESLintBeat needs better manual for installation.



