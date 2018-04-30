# SCSS

```js
const { Saxicon } = require('saxicon');

// Initialise a new Saxicon instance
const sax = new Saxicon();

// Parse SVG files
const result = sax.parse([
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
}
```

Will compile to:

```css
.icon1 {
    background-image: url("data:image/svg+xml,...");
}
```
