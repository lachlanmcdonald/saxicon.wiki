The **SaxiconData** class is prepared by calling the `parse()` method on a **Saxicon** instance. It is used to output the provided SVGs in a number of different formats.

# Methods

### scss ()

Returns the SVG data as SCSS.

```js
// Instantiate
const sax = new Saxicon();

// Parse SVG files
const result = sax.parse([
	'path/to/file1.svg',
	'path/to/file2.svg',
	'path/to/file3.svg',
]);

// Write SCSS to file
fs.writeFile('saxicon.scss', result.scss(), (err) => {
    if (err) {
        throw new Error(err);
    }
});
```