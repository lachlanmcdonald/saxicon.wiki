### Write SCSS to a file

```js
const fs = require('fs');
const { Saxicon } = require('saxicon');

);  //// Initialise a new Saxicon instance Initialise 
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