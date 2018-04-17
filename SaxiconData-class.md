The **SaxiconData** class is prepared by calling the `parse()` method on a **Saxicon** instance. It is used to output the provided SVGs in a number of different formats.

# Methods

### scss ()

Returns valid input SVG as SCSS.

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
