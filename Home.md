# NovaSheets

A lightweight CSS preprocessor that is simple but powerful.

For testing NovaSheets syntax, see [this demo page](https://nixinova.github.io/NovaSheets/test/).

## Why NovaSheets?

Unlike other CSS prepocessors which compile stylesheets when the site is built, NovaSheets is purely JavaScript and stylesheets are converted in the browser. NovaSheets has very simple, versatile syntax that is easy to pick up and use, as it builds largely off of CSS itself, with the addition of custom variables and functions. NovaSheets parses in plain text which means you do not have to worry about type conversions or escaping, giving you complete power over your stylesheets.

## Installation
*Main page: [Installation](Installation)*

NovaSheets styles can be loaded from both external and internal stylesheets.

External stylesheets are imported similarly to regular CSS stylesheets but with the `rel` attribute set to `novasheet` or `novasheets` instead of `stylesheet`:
```html
<link rel="novasheet" href="style.nss">
```

Internal stylesheets are declared by setting the `type` attribute of any tag to `novasheet` or `novasheets`:
```html
<script type="novasheet">
/* ... */
</script>
```

For an example of NovaSheets in a live context, see [this demo page](https://nixinova.github.io/NovaSheets/test/).

## Syntax
*Main page: [Syntax](Syntax)*

NovaSheets [variables](Syntax#Variables) are created by starting a line with `@var ` followed by the variable name, with the variable contents found on the lines beneath, all the way until either another `@var` declaration, a `@const` declaration, or the `@endvar` keyword. Variable contents can also be placed on the same line as its declaration, with the two separated by an equals sign (`=`). For example, `@var theme color = #f45a1e` declares a variable called "theme color" with a value of "#f45a1e".
Variables are subtituted using the format `$(variable name | <param1> = <argument1> | <param2> = <argument2> | ...)` (leading and trailing spaces are optional). A variety of [build-in variables and functions](Default-variables) are available for you to use.