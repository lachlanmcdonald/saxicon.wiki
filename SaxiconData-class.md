> The **SaxiconData** class is initialised by calling the `parse()` method on a **Saxicon** instance.

 - [Methods](#methods)
     - [`scss ()`](#scss-)
 - [Member](#member)
     - [.errors](#errors)
     - [.exportable](#exportable)
     - [.data](#data)
     - [.options](#options)
 - [Data](#data-1)

# Methods

### scss ()

Returns a SASS snippet that can be used to generate colorized SVGs (with both single or multi-colored shapes) within SASS, embedded as a data-URI. See [SCSS Output](https://github.com/lachlanmcdonald/saxicon/wiki/SCSS-output).

# Member

### .errors

Returns an array for each input SVG that encountered errors when parsed.

### .exportable

Returns an array for each input SVG that was parsed without errors (although warnings may still be present).

### .data

Returns an array of all input SVG data

### .options

Returns the options passed to Saxicon when this instance was initialised.

# Data

When each SVG is parsed, and object is created with the following structure. These objects are retrieved with `.data`, `.exportable` or `.errors`.

All parsed SVGs will contain the following keys, even when an unrecoverable error occurs during parsing:

- `errors`
- `path`

A successfully parsed SVG will contain the following keys:

- `iconName`
- `components`
- `path`
- `warnings`
- `width`
- `height`

```js
{
    components: [
        "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 134 134\"><rect width=\"134\" height=\"134\" fill=\"",
        "black",
        "\"/></svg>"
    ],
    iconName: "black1",
    path: "svgs/basic/black1.svg",
    warnings: [],
    errors: [],
    width: 134,
    height: 134
}
```