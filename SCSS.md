> This documentation concerns SCSS the output of the `SaxiconData.scss()` method, and how to use it to embed SVGs within your stylesheets.

 - [Mixins](#mixins)
     - [sax](#sax--icon--keywords-)
     - [sax-width & sax-height](#sax-width-icon-sax-height-icon)
     - [sax-classes](#sax-classes-color-prefix)
 - [Usage](#usage)
   - [Single color SVGs](#single-color-svgs)
   - [Multi-color SVGs](#multi-color-svgs)
   - [Browser support](#browser-support)
   - [Troubleshooting](#troubleshooting)
 - [Examples](#examples)

# Mixins

### sax ( $icon , $keywords... )

- **$icon** ([String][sass-string]): Icon name
- **$keywords...** Color replacements, see below

Returns the specified icon, either in a single color or in multiple colors, as a data-URI. Colors are converted to a six-digit hex string (alpha is not included). Raises an error if the icon does not exist.

To replace a single color:

```scss
.arrow {
    background-image: sax(arrow, #000);
}
```

To replace with multiple-colors:

```scss
.arrow {
    background-image: sax(arrow, $red: #d700ee, $blue: #9600bb);
}
```

To replace with some colors and an optional default:

```scss
.arrow {
    background-image: sax(arrow, #000, $red: #d700ee);
}
```

### sax-width ($icon) sax-height ($icon)

- **$icon** ([String][sass-string]): Icon name

Returns the icon's width or height in pixels, as defined by the SVG's `width` and `height` attributes (or the `viewBox` attribute). This isn't guaranteed to be a whole-number if the SVG uses fractional dimensions. Raises an error if the icon does not exist.

```scss
.arrow {
    background-size: sax-width(arrow) sax-height(arrow);
    width: sax-width(arrow);
    height: sax-height(arrow);
}
```

```css
.arrow {
    background-size: 9px 12px;
    width: 9px;
    height: 12px;
}
```

### sax-classes ($color, $prefix)

- **$color** ([Color]([sass-color]))
- **$prefix** ([String][sass-string]): Prepended to every rule. Defaults to `.icon-`.

Outputs a class for every icon in the specified color. This mixin also outputs a `width`, `height` and `background-size` based on the SVG's original dimensions.

```scss
@include sax-classes(red, ".icon-red-");
```

```css
.icon-red-up-arrow {...}
.icon-red-left-arrow {...}
.icon-red-down-arrow {...}
.icon-red-right-arrow {...}
```

# Usage

## Single color SVGs

To output a SVG in a single color, you can call the `sax` function with a single color:

```scss
.red-arrow {
    background-image: sax(arrow, #F00);
}
```

Which will compile to:

```css
.red-arrow {
    background-image: url("data:image/svg+xml,...");
}
```

## Multi-color SVGs

To output a SVG in multiple colors, first you must replace the `stroke` and `fill` attributes in your SVG with a [color keyword](https://www.w3.org/TR/SVG/types.html#ColorKeywords) — i.e. `red`, `magenta`, etc. The keyword you choose are used as a reference for when you want to replace that color in your SASS.

For example, with the following SVG:

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
    <rect fill="red" x="0" y="0" width="10" height="10"/>
    <rect fill="blue" x="10" y="10" width="10" height="10"/>
</svg>
```

You can replace these colors in your SASS with:

```scss
.arrow {
    background-image: sax(arrow, $red: #d700ee, $blue: #9600bb);
}
```

If you do not include a replacement color, the original color (as defined in the SVG) will be used instead. Whilst this is useful for debugging, you can also set a default replacement color as the second argument for when a keyword is omitted:

```scss
.arrow {
    background-image: sax(arrow, #000, $red: #d700ee);
}
```

Additionally, you can use a [variable arguments](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#variable_arguments) for consistent theming:

```scss
$theme: ("red": #d700ee, "blue": #9600bb);

.arrow {
    background-image: sax(arrow, $theme...);
}
```

## Browser support

Data URI-encoded SVG files are supported in all ever-green browsers (Chrome, Firefox, Safari, and Edge) and Internet Explorer 9+.


## Troubleshooting

#### SVG display issues in IE

SVGs, when resized using `background-size` sometimes clip beyond the element's boundaries or appear mis-aligned. This especially occurs when using a value of `cover` or `contain`.

Whilst not identical, values of `100% auto` or `auto 100%` (or absolute values in pixels) should to fix these display issues.

#### "Variable keyword argument map must have string keys"

When using [variable arguments](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#variable_arguments), keys must be strings, as shown below:

```scss
$theme: ("red": #d700ee, "blue": #9600bb);
```

With [certain versions of libsass](https://github.com/sass/libsass/issues/2352), you may recieve a `Segmentation fault: 11` error instead of the above error message.

#### Reducing redundancy in generated CSS

You may find your generated CSS can become large if you reuse the same icon and color combination across a number of selectors.

One solution is to extend a [placeholder selector](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#placeholder_selectors_):

```scss
%icon-arrow-red {
    background-image: sax(arrow, red);
    background-size: sax-width(arrow) sax-height(arrow);
    width: sax-width(arrow);
    height: sax-height(arrow);
}

.a {@extend %icon-arrow-red;}
.b {@extend %icon-arrow-red;}
.c {@extend %icon-arrow-red;}
```

```css
.a, .b, .c {
    background-image: url("data:image/svg+xml, ... ");
    background-size: 9px 12px;
    width: 9px;
    height: 12px;
}
```

You can also create placeholder selectors for every icon at once with the `sax-classes()` mixin:

```scss
@include sax-classes(red, '%icon-');

.a {@extend %icon-arrow;}
.b {@extend %icon-arrow;}
.c {@extend %icon-arrow;}
```

Keep in that mind that selectors which `@extend` placeholder selectors are included in your CSS output at the location where the placeholder selector was defined. Be mindful of specificity, if you wish to change these classes later.

# Examples

```js
const { Saxicon } = require('saxicon');

// Initialise a new Saxicon instance
const sax = new Saxicon();

// Parse SVG files
const result = sax.parseSync([
    'path/to/icon1.svg',
    'path/to/icon2.svg',
    'path/to/icon3.svg',
]);

// Write SCSS to file
fs.writeFile('saxicon.scss', result.scss(), (err) => {
    if (err) {
        throw new Error(err);
    }
});
```

Then in your SCSS:

```scss
.icon1 {
    background-image: sax(icon1, #F00);
    width: sax-width(icon1);
	height: sax-height(icon1);
	
    background-repeat: no-repeat;
    background-position: center center;
    background-size: cover;
}
```

Will compile to:

```css
.icon1 {
    background-image: url("data:image/svg+xml,...");
    width: 123px;
    height: 123px;
    
    background-repeat: no-repeat;
    background-position: center center;
    background-size: cover;
}
```
