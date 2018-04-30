 - [Browser support](#browser-support)
 - [Troubleshooting](#troubleshooting)
   - [General](#general)
       - [SVG display issues in IE](#svg-display-issues-in-ie)
   - [SCSS](#scss)
       - ["Variable keyword argument map must have string keys"](#variable-keyword-argument-map-must-have-string-keys)
       - [Reducing redundancy in generated CSS](#reducing-redundancy-in-generated-css)
# Browser support

Data URI-encoded SVG files are supported in all ever-green browsers (Chrome, Firefox, Safari, and Edge) and Internet Explorer 9+.

# Troubleshooting

## General

#### SVG display issues in IE

SVGs, when resized using `background-size` sometimes clip beyond the element's boundaries or appear mis-aligned. This especially occurs when using a value of `cover` or `contain`.

Whilst not identical, values of `100% auto` or `auto 100%` (or absolute values in pixels) should to fix these display issues.

## SCSS

#### "Variable keyword argument map must have string keys"

When using [variable arguments](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#variable_arguments), keys must be strings, as shown below. With [certain versions of libsass](https://github.com/sass/libsass/issues/2352), you may recieve a `Segmentation fault: 11` error instead of the above error message.

```scss
$theme: ("red": #d700ee, "blue": #9600bb);
```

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
