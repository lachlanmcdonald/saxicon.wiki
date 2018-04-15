**Saxicon includes two sets of tests:**

* Unit tests with [Jest](https://facebook.github.io/jest/)
* Visual tests

# Configuration

Before you begin, you will need both:

* Ruby SASS — available in your test environment as `sass`
* A wrapper around libsass (like SassC) — available in your test environment as `sassc`

To update these paths, or to modify SASS engines are used, look for the `testConfig.engines` property in `package.json`. The default configuration is:

```js
"testConfig": {
    "engines": {
      "sassc": "sassc --style compact",
      "Ruby": "sass --style compact --no-cache"
    }
}
```

# Jest

To run the tests:

```
jest
```

# Visual tests

To run the tests:

```
node visual-test.js
```

Tests will be output in the `tests` folder, which you can preview in your choice of SVG-compliant browser.

For each test, the left image is the output of Saxicon, and the right image is a preview of the expected output. Some slight colour variation may be present, which can be ignored.