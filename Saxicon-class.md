The **Saxicon** class is used to process SVGs and returns a **SaxiconData** class for outputting data URI's.

```js
const saxicon = require('saxicon');
const sax = new Saxicon(options);
```

# Methods

### _new_ Saxicon (_options_ = `{}`)

Initialise a new instance of the **Saxicon** class with the provided options (see following section.)

### removeInsignificantWhitespace (doc)

_Static_. Returns a SVG document with all insignificant (unnecessary) whitespace removed.

### getXMLDeclarationString (_version_ = `'1.0'`, _encoding_ = `'utf8'`)

_Static_. Returns an XML Declaration with the provided encoding and version.

### parse (_paths_)

Parse an array of `paths`, returning a new **SaxiconData** instance.
