# SVG path bounding box calculator

Compute the bounds of an SVG path from its `d` attribute. Pass the path data directly, without the surrounding `<path>` element.

## Node.js

Install the package locally with `npm install svg-path-bounding-box`.

```js
const bounds = require('svg-path-bounding-box');
const box = bounds('M300,200 h-150 a150,150 0 1,0 150,-150 z');

console.log(box.toString()); // 150 50 300 300
console.log(box.minX, box.minY); // 150 50
console.log(box.width, box.height); // 300 300
```

The four numbers in the string are the minimum x and y coordinates followed by the width and height. Use `box.maxX` and `box.maxY` for the opposite corner.

The package exposes a CommonJS module. For browser use, bundle it with its dependencies before loading it in a page.

## Command line

```sh
npm install -g svg-path-bounding-box
svg-path-bounding-box -h
```
