> The `SaxiconData` class is initialised by calling the `parse()` method on a `Saxicon` instance.

 - [Methods](#methods)
     - [`scss ()`](#scss-)
 - [Members](#members)
     - [.errors](#errors)
     - [.exportable](#exportable)
     - [.data](#data)
     - [.options](#options)
 - [Data](#data-1)

# Methods

### scss ()

Returns a SASS snippet that can be used to generate colorized SVGs (with both single or multi-colored shapes) within SASS, embedded as a data-URI.

See [SCSS](https://github.com/lachlanmcdonald/saxicon/wiki/SCSS) for usage.

# Members

### .errors

Returns an array for each input SVG that encountered errors when parsed.

### .exportable

Returns an array for each input SVG that was parsed without errors.

### .data

Returns an array of all input SVG data.

### .options

Returns the options passed to Saxicon when this instance was initialised.

# Data

When each SVG is parsed, and object is created with the following structure. These objects are retrieved by accessing the `.data`, `.exportable` or `.errors` members on a `SaxiconData` instance.

All parsed SVGs will contain the following keys:

- **path**  
  Path to the parsed SVG.
- **errors**  
  An array of errors encountered whilst parsing.

In addition, a successfully parsed SVG will contain the following keys:

- **iconName**  
  The icon name as returned by the `iconName` callback.
- **components**  
  An array of raw data, split by color keyword. This array can be joined to retrieve the complete SVG string.
- **width**  
  SVG width, as authored.
- **height**  
  SVG height, as authored.

**Notes:**

- If no errors are encountered, `errors` will be empty.
- `width` and `height` may be `null` if the SVG did not contain a `width` and `height` or `viewBox` attributes.

**Sample:**

```js
{
    components: [
        "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 134 134\"><rect width=\"134\" height=\"134\" fill=\"",
        "black",
        "\"/></svg>"
    ],
    iconName: "black1",
    path: "svgs/basic/black1.svg",
    errors: [],
    width: 134,
    height: 134
}
```
