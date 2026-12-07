# Changelog

## 1.2.1

Updates of the dependencies with a security advisory. The code of the library is not changed.

### Security

- The packages below are updated to the version which fixes their advisory, in `yarn.lock` and without a change
  to a version range in any `package.json`. They are reached by the development tools (jest, eslint, webpack and the
  dev server of the showcase), not by the code of the library.
  - `http-proxy-middleware` 4.2.2, from the dev server of the showcase:
    [GHSA-hvp5-3mrg-q5hg](https://github.com/advisories/GHSA-hvp5-3mrg-q5hg) (high, a crash of the proxy by an
    `Upgrade` request when `ws` is on) and [GHSA-vp89-2qrg-8fwc](https://github.com/advisories/GHSA-vp89-2qrg-8fwc)
    (medium, a second request smuggled when `fixRequestBody` runs before the body arrives). The dev server of the
    showcase has no proxy.
  - `cross-spawn` 7.1.2: [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh) (high, argument
    injection on Windows).
  - `minimatch` 11.0.10: [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) (medium) and
    [GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w) (low, a key of the prototype goes
    round the weighting of the cache keys).
  - `ws` 8.23.1 ([advisory 1251030](https://www.npmjs.com/advisories/1251030), high, memory exhaustion by the
    automatic pong responses) and `terser` 5.51.4 ([advisory 1251040](https://www.npmjs.com/advisories/1251040),
    moderate, the sources of the input leak through the source map).
- The library depends on `csstype` and `fabric` only. An application gets `ws` through `fabric` and its optional
  `jsdom`, which allow `ws` 8.23.0 and later, so the version is the one of the lockfile of the application, and
  `yarn upgrade ws` (or `npm update ws`) brings it to a fixed one.

### Packaging and tooling

- `resolutions` in the `package.json` of the repository keep `glob` at `^14.0.2` and `minimatch` at `^11.0.1` for
  the whole tree, as `jest` and its coverage tool still depend on `glob` 13. They can go when `jest` depends on
  `glob` 14.
- `.github/dependabot.yml`: Dependabot opens a pull request each week for the npm packages (the workspaces share the
  lockfile of the root) and for the GitHub Actions. The minor and patch updates of the dependencies are in one pull
  request, those of the development dependencies in another, and a major update has its own.
- The `csstype` dependency of the library is `^3.2.4` (it was `^3.2.3`), a patch update of the types of the `style`
  property. The other dependency of the library, `fabric`, is not changed.

## 1.2.0 (2026-11-22)

The bucket fill tool, group and ungroup, strokes of a pen as wide as the pressure on it, the export at the resolution of the background image, panels of the showcase which can be moved, and fixes to undo and redo of a move.

### Added

- The panels of the showcase (the tools, the properties, the settings and the preview) can be moved, for the
  times when they are over the drawing: a grip at the top left of each is dragged by a mouse, a pen or a finger, or
  moved with the arrow keys. A double click on it, Home, or "Put the panels back" in the menu puts them back. The
  library is not changed.
- The `pressureSensitive` property (#136): the strokes of the pencil which a pen (a stylus) draws are as wide as
  the pressure on it, read from `PointerEvent.pressure`. `lineWidth` is the width at a medium pressure, and a stroke
  is between a tenth and twice of it. The strokes of a mouse and of a finger are drawn as before, and the canvas
  still reads the mouse and the touches, so the pinch zoom is not changed. Such a stroke is a filled path, saved
  as the type `PressureStroke` with the discs along it (a few kilobytes for a long stroke, where the commands of
  the path would be a few hundred), one object and one undo step. The showcase has a Pen pressure switch for the pencil.
- Group and ungroup (#42): `group()` makes one object of the selected objects, `ungroup()` takes it apart,
  and `canGroup()` and `canUngroup()` tell whether they can be used. A group is moved, scaled, rotated,
  copied and removed as one object, and `toJSON()` saves it (as a `SketchGroup`) and `value`,
  `defaultValue` and `fromJSON()` load it. Each is one undo step, and the group is put back as the same
  object, so the modifications of it can still be undone. The text box of a rectangle label goes into the
  group with its rectangle. The showcase has Group and Ungroup buttons in the selection panel, with Ctrl G
  and Ctrl Shift G.
- The bucket fill tool: `tool="bucket-fill"`, `Tools.BucketFill` and `Types.Tool.BUCKET_FILL`. A click fills
  the area which is closed around it with `fillColor` (with `lineColor` while `fillColor` is transparent, its
  default). Lines, rectangles, circles, polygons, strokes of the pencil, texts, the overlay image and any other
  object close an area, whatever their color. The background color and the background image do not, and nor
  does a dashed line, which has gaps. The area has to be closed within the canvas as it is shown (with the zoom
  and the position of the view): when the color would get out, a click fills nothing. The fill is an object of
  the sketch (a path, saved by `toJSON()` as a `BucketFill` and loaded by `value`, `defaultValue` and
  `fromJSON()`), one undo step, and it scales with the canvas. It is under the lines which close the area, a
  pixel under their edge, and over the object the area is in, so a click in a filled rectangle fills what its
  lines leave of it, and an area which has a fill is filled again over it. The cursor is a bucket with a drop
  of the color.
- The showcase has a Bucket fill button in the tool selector (key F), with the fill color only in its
  properties, as the other properties do not matter to it.
- `toDataURL({ multiplier: "original" })` (#75): the drawing at the resolution of the background image, one
  pixel of the picture for each pixel of the image, at any size of the canvas. Without a background image the
  multiplier is 1. An image which is scaled differently in the two directions is exported at the larger
  scale, so no pixel of it is lost.
- `getOriginalSize()`: the size of the background image in pixels, as the file has it, and the new
  `Types.SketchSize`. A canvas of that size shows the image pixel for pixel.
- The showcase has an Original size button in the Canvas tab, which gives the canvas the size of the
  background image, and its download has the resolution of the image.

### Changed

- Undo of a removal puts the object back where it was among the objects, and not on top of them. Redo of an
  addition does the same for an object which was added under the others, as the fill of the bucket is, so a fill
  never covers the lines which close it after an undo and a redo.

### Fixed

- Undo and redo of a move, scale or rotation of a straight line (the line tool) put the line at the top left
  corner of the canvas, where it was not seen. A line has its points relative to its center, and setting them
  again moved it to the origin. Undo and redo now set the properties which the modification changed, and no
  others.
- Undo after the move, scale or rotation of a selection of many objects removed the last object which was drawn,
  as the modification of a selection was not recorded. It is now one action, which undo and redo apply to all
  the objects of the selection, and the selection is left when they do.
- Undo of the move of a rectangle with a label made the rectangle disappear, as it went back to the size it had
  when the pointer was pressed to draw it, and left its text box behind. They go back together, to where they
  were.
- Undo of a modification goes back to the state of the object when the pointer was pressed on it, and not to the
  one it had when it was added or last modified by the history. A modification which changes nothing is not an
  action to undo.
- The drawing is scaled by exact factors when the canvas is resized. The factors were rounded to two
  decimals, which left the drawing and the background image a little off their size, and the error added up
  with every resize, so a canvas could not go back to the size it had.

### Packaging and tooling

- The bucket fill is in the private package `packages/bucket` (`@react-sketch/bucket`), which `react-sketch`
  bundles too, so nothing new is installed for the users of the library. `yarn build:packages` builds the three
  private packages, and `yarn typecheck`, `yarn build` and `yarn test` run it first. Its tests are in
  `react-sketch`: the ones with real pixels run in the node environment of Jest, with the node build of fabric.

## 1.1.0 (2026-11-04)

The eraser, laser pointer and polygon tools, pinch zoom, and features that forks of react-sketch had, written again for the TypeScript code and fabric 7.

### Added

- The eraser tool (#82): `tool="eraser"`, `Tools.Eraser` and `Types.Tool.ERASER`. It erases parts of the
  objects (lines, shapes, images, text) with the width of `lineWidth`, and its cursor is a circle of the
  size of the brush (the crosshair for a brush over 124 pixels, the most a browser shows). One stroke is
  one undo step. The erased parts are kept on the objects, so `toJSON()` saves them and `value`,
  `defaultValue` and `fromJSON()` load them. The background color and the background image are not
  erased. The brush is the code of `@erase2d/fabric` by @ShaMan123 (MIT).
- The showcase has an Eraser button in the tool selector.
- The overlay image: `setOverlayFromDataUrl()` and `removeOverlayImage()` (#73). The image is drawn above
  the objects and takes no mouse events, so it can be an outline to draw within. It is saved by
  `toJSON()`, drawn by `toDataURL()`, scaled when the canvas is resized, and removed by `clear()`. It
  takes the options of `setBackgroundFromDataUrl()`. From `addOverlayImg` of @yerffejytnac.
- The `backgroundImage` and `backgroundImageOptions` properties (#51): the background image from a
  property, set when the component mounts and when it changes. It takes the place of the background image
  of `value` and `defaultValue`. From the `backgroundImage` property of @subforce-solutions.
- The `crossOrigin` option of `addImg()`, `setBackgroundFromDataUrl()` and `setOverlayFromDataUrl()` (#33,
  #95). `addImg()` requests the image without CORS as before, unless it is given, so a canvas with a
  cross-origin image can be exported. The background and the overlay images are requested with
  `"anonymous"` as before, and `null` shows an image of a server without CORS headers, at the cost of a
  tainted canvas. From `react-sketch2` of @x5engine.
- The showcase has an Overlay section (a sample outline, an image of your own, remove), a
  `backgroundImage` tab that uses the property, and a CORS switch for "Load Image from URL". The fit
  switches of the Background section also apply to the background image that is already set.
- The laser pointer tool: `tool="laser-pointer"`, `Tools.LaserPointer` and `Types.Tool.LASER_POINTER`. A
  line follows the pointer, gets thinner towards its start and disappears about a second after it was drawn,
  with the color and the weight of the line (`lineColor`, `lineWidth`) and a glow. It is only drawn on the
  top canvas of fabric, so it is not an object of the sketch: it is not in `toJSON()` or `toDataURL()`, it
  is not an undo step, and neither `onObjectAdded` nor `onChange` is called for it. Another tool clears what
  is left of the line.
- The showcase has a Laser pointer button in the tool selector. The laser pointer keeps its own line color
  and weight (red, 8px to start with), apart from the other tools.
- The polygon tool (#96): `tool="polygon"`, `Tools.Polygon` and `Types.Tool.POLYGON`. Each click or tap
  places a vertex, where the pointer is released, and a line follows the pointer from the last one (on
  touch, while the finger is down). The polygon is closed by a click or tap on the first vertex (within 10
  pixels, 20 on touch), by a double click or double tap, or by the Enter key, and the Escape key cancels
  it. It needs three vertices. It takes `lineColor`, `lineWidth` and `fillColor` as the rectangle does. The
  polygon in progress is only drawn on the top canvas: when it is closed it is one `fabric.Polygon` and one
  undo step, `onObjectAdded` is called once with it, and `onChange` is called once, not for each vertex. Its
  vertices are in `points` of the object. Switching to another tool keeps a polygon with three vertices and
  drops one with fewer, and `zoom()` and the resize of the canvas scale the polygon in progress with the
  objects.
- The showcase has a Polygon button in the tool selector, with a hint of how to close the polygon.
- The `lineStyle` property and the `Types.LineStyle` type: `"solid"` (the default), `"dashed"`, `"dotted"` or
  `"dash-dot"`, with the dashes and the dots following `lineWidth`. The pencil, line, arrow (its shaft),
  rectangle, rectangle label, circle and polygon draw it, and the polygon in progress is shown in it. A
  change is for the next drawing. It is saved by `toJSON()` and loaded by `fromJSON()` with the object.
  The highlighter, the eraser and the laser pointer do not draw it.
- The showcase has the line styles in the Line section.
- Pinch zoom (#84): two fingers on the canvas zoom and pan its view, about the point between the fingers. The
  `pinchZoom` (default `true`), `minZoom` (0.5) and `maxZoom` (8) properties, the `onViewChange` callback and
  the `resetView()` method. The view is the viewport of the canvas, the objects stay where they are: it is not
  in `toJSON()`, not an undo step, and `onChange` is not called for it. The canvas cannot be taken out of sight.
  When the second finger comes, what the first one started (a line, a shape, a free stroke, the eraser, a vertex
  of a polygon) is dropped and leaves no object nor undo step, so a polygon in progress is not disturbed.
- The showcase has a Preview section (#150): a small copy of the whole drawing, drawn again after each
  change with `toDataURL({ multiplier })`, with a frame on it for the part which the canvas shows when the
  view is zoomed or panned. The README has the same in "A preview of the drawing".
- The showcase has a View section for the pinch zoom (the switch, the smallest and the largest zoom, and the
  view as `onViewChange` reports it) and a reset button above the canvas, which also takes back the zoom in and zoom out buttons.
- The showcase has keyboard shortcuts for the tools, undo, redo, copy, paste, delete, save and zoom, listed by `?`.
- The showcase is deployed to <https://tbolis.github.io/react-sketch/> by `.github/workflows/pages.yml`, when the
  library, the showcase or their dependencies change on `main`, and on demand from the Actions tab.
- The page of the showcase has a link preview (Open Graph and Twitter card tags, with a 1200 x 630 image), so a
  link to it shows a title, a description and an image in chats and on social networks. It also has PNG icons
  (32 pixel and Apple touch) next to the icon file.

### Changed

- Each tool starts from the default cursor of free drawing (the crosshair), so the cursor of the pencil or
  of the eraser is not kept by the highlighter.
- `toDataURL()` draws the whole drawing, whatever the zoom and pan of the view of the canvas (pinch zoom, and
  the pan tool, which moved what the image showed).
- `clear()` also removes the overlay image.
- The showcase starts with the pencil tool selected, it was the line.
- When several images are asked for the overlay (or the background), only the last request is set.
- `onChange` is called when the sketch changed, and not after every mouse up and mouse out (#80): an object
  was added, changed or removed since the mouse was pressed. A click which only selects, a drag of the pan
  tool and a pointer which comes and goes do not call it, and a drawing which the mouse leaves the canvas
  in the middle of calls it once. `undo`, `redo` and the load of a value call it as before.
- The showcase is a new application, with the same scenarios and settings. The canvas fills the window and the
  panels float over it: a toolbar with the tools (and the letter and number keys of the tools), a properties panel
  (line color, fill, weight and style, and the actions on the selected objects), a settings panel with the
  Scenario, Canvas and Insert tabs, undo and redo next to the menu, zoom at the bottom, a preview with the frame
  of the view, a hint for the tool in use, and a menu with the saved drawings, the download, the keyboard
  shortcuts and the light, dark and system color schemes. It has a layout for small screens.
- The showcase runs on Material UI 9.5, with CSS variables, color schemes and the keyboard focus ring of
  `theme.focusVisible`.
- The sample drawings of the showcase scenarios `defaultValue` and `value` are put in the middle of the canvas.
- The favicon of the showcase is the brush of the react-sketch logo, as an icon file with 16, 32, 48 and 64 pixel
  images. The old file held one 512 pixel image, which Chrome could not decode.

### Fixed

- The arrow tool: an arrow which is drawn is not selectable, as the other shapes are. A press on an earlier
  arrow selected it and a drag moved it, instead of drawing the new arrow, so an arrow could not be drawn
  over or across another one.
- The arrow tool: an arrow is one undo step, and `onObjectAdded` is called once with it, and
  `onObjectRemoved` is not called. The line and the head which are shown while the arrow is drawn were
  recorded and announced too, so an arrow took three undos, and `onObjectAdded` was called three times.
- The tools which draw a shape or pan (line, arrow, rectangle, rectangle label, circle, polygon, pan and
  the default tool) freeze the objects which are added while they are in use too: an image from `addImg()`,
  a text from `addText()`, a pasted object, and one which undo brings back. They were selectable, so a press
  on an image drew nothing and moved the image instead, with the arrow or any other of these tools. They are
  selectable again when the select tool takes over.
- The rectangle label tool: the canvas has two listeners for all the labels, not two more for each label
  that is drawn. They were never removed, so they stayed after a label was deleted or the canvas was
  cleared, and a canvas that is drawn on for long kept more of them. A label still follows its rectangle
  when undo and redo take it off the canvas and put it back.
- A value which cannot be loaded (`value`, `defaultValue`, `fromJSON()`) no longer breaks the canvas. Its
  undo history is kept, and the canvas draws the objects added afterwards again: fabric turned that off
  while it loaded and on again only when the load worked. The error is not hidden: it is thrown as an
  uncaught error, as it was.
- A value which loads slowly (an image) can no longer replace a newer value which loaded faster. A newer
  value cancels the load of the older one.
- Server rendering no longer warns about a mismatch when the page hydrates: the canvas element has no random
  `id` any more, which nothing used.
- The background image follows the canvas when it is resized, and `zoom()` scales it too, so the drawing stays
  on it. Before, the resize changed its width and height, which does not stretch an image.
- The README and the CHANGELOG say what loading a value does to the undo history: it starts again with the
  loaded objects, so each of them can be undone, as in 0.5.x.

### Removed

- The unused helpers `pointerPosition` and `uuid4`. They were not exported by the package.

### Packaging and tooling

- The code of `@erase2d/fabric` 1.2.2 is in the private package `packages/eraser`
  (`@react-sketch/eraser`), with its license, and `react-sketch` bundles it. Nothing new is installed for
  the users of the library, and the externals of the bundle are still `react` and `fabric`. The license is
  in `dist/index.js.LICENSE.txt`. `yarn typecheck`, `yarn build` and `yarn test` build the package first.
- The laser pointer brush is in the private package `packages/laserpointer` (`@react-sketch/laserpointer`),
  which `react-sketch` bundles too. `yarn build:packages` builds both private packages, and
  `yarn typecheck`, `yarn build` and `yarn test` run it first.
- CI also runs on Node.js 26, with 22 and 24 (`engines` already allowed it).
- CI also runs the tests on React 18 (`REACT=18 yarn test`; React 18 is installed as `react-18` and
  `react-dom-18` for it), as the peer range says React 17 to 19. React 17 is not tested, Testing Library 16
  does not support it.
- The showcase loads no font or script from another site, it uses the system font, and it tells the user when
  the canvas cannot be exported because an image of another site does not allow it (CORS).

## 1.0.0 (2026-10-23)

Rewrite in TypeScript. The component API of 0.5.x is kept (properties, methods, the named exports
`SketchField` and `Tools`, and the default export). The differences in behavior are listed below.

### Packaging and tooling

- The repository is a Yarn 1 workspaces monorepo: `packages/react-sketch` (the library) and
  `packages/showcase` (the demo application, private). The legacy JavaScript sources in `src/`, the
  `examples/` folder and the `webpack/` configurations of 0.5.x are removed.
- The library is written in TypeScript and ships its type declarations (`dist/index.d.ts`, #94). The
  hand-written `types/index.d.ts` of 0.5.x is removed.
- React 17, 18 and 19 are supported. `react` is a peer dependency (`^17.0.0 || ^18.0.0 || ^19.0.0`).
  `react-dom` and `prop-types` are no longer dependencies of the library.
- fabric 7.4 (`fabric` `^7.4.0`) is a dependency of the library. 0.5.x bundled fabric into the build
  (fabric 3.5 at 0.5.6), now it is installed next to the library and is external in the bundle. fabric
  7.4 fixes the stored XSS advisories of fabric versions before 7.2 and 7.4 that have no patch in fabric
  4 to 6. fabric types are not part of the public declarations of the package.
- Developing requires Node.js 22.22.1 or later (`engines` in the root `package.json`, `.nvmrc` has 24). The
  package itself has no Node.js requirement. The `node >= 8` engine of 0.5.x and the Node.js 6, 7 and 8
  notes are removed.
- New build output in `packages/react-sketch/dist`: `index.js`, a UMD bundle (global `ReactSketch`)
  with `react`, `react/jsx-runtime` and `fabric` as externals, with a source map, and `index.d.ts`.
  Built with webpack 5, ts-loader and `tsc`. `main`, `types` and `files` of the package point to it.
- The showcase replaces `examples/`: React 19, `@mui/material` 9 and MobX 7, with a tools panel, an
  actions toolbar and the scenarios `defaultValue`, `value` with `forceValue`, and `addImg`. It runs
  with `yarn start` on port 23000 and uses the sources of the library, no build needed first (#163).
  Text is added in the line color (#78).
- Toolchain: TypeScript 6, ESLint 10 (flat config) with typescript-eslint and @eslint-react, Prettier 3, Jest 30 with
  ts-jest and Testing Library (replacing karma, enzyme and the Jest 23 setup of 0.5.x), husky 9 with
  lint-staged. GitHub Actions (`.github/workflows/ci.yml`, Node.js 22 and 24) replaces Travis CI.
- Documentation: README rewritten (#108), with every property, method and callback (#120, #130),
  examples of saving and loading drawings (#158, #165), of images, text and export (#71, #155), and the
  note that the JSON includes the added images and the background image (#58). Code of conduct updated to
  Contributor Covenant 2.1, README files added for the package and the showcase.

### Removed

- Support for Internet Explorer 11: the `Object.assign` polyfill (`src/polyfill.js`) is not ported and
  the pointer helpers no longer have IE specific code.

### Exports

- Named exports: `SketchField`, `Tools` and `Types`. The default export is the component, which also
  carries `SketchField` and `Tools`, so `import Sketch from "react-sketch"` with `<Sketch />`,
  `Sketch.SketchField` and `Sketch.Tools.Pencil` work as in 0.5.x.
- `Tools` has the keys and values of 0.5.x: `Select`, `Pencil`, `Line`, `Arrow` (#166), `Rectangle`,
  `RectangleLabel`, `Circle`, `Pan`, `DefaultTool` and `Highlighter`.
- `Types` is new: the `Tool` enumeration (the values of `Tools`, including `"rectangle-label"` and
  `"default-tool"`), `Tools`, and the types `SketchProperties`, `SketchEvent`, `SketchObject`,
  `SketchValue`, `SketchData`, `DataUrlOptions`, `ImageOptions`, `BackgroundOptions` and `TextOptions`.

### Added

- The `autoresize` property (default `true`). It switches the resize of the canvas on window resize on
  and off. In 0.5.x the canvas always followed the window.
- The `Types` namespace, see Exports.
- The `removeBackgroundImage()` method. In 0.5.x the background image set with `setBackgroundFromDataUrl`
  could only be removed with `clear()`, which also removes the objects. When several background images
  are asked for, or one is removed while it is loading, only the last request is set.

### Changed

- The default `tool` is `"select"`. In the published 0.5.1 it was `"pencil"`, so a click started a stroke
  and objects present at start could not be selected or dragged (#100). In the unreleased 0.5.2 to 0.5.6
  it was `null`, which meant no tool: objects could be moved and nothing was drawn. `null` is still
  accepted and is treated as `"select"`. An unknown tool name selects `"pencil"`, as before (#14).
- The Highlighter tool no longer throws for a `lineColor` it cannot convert (for example `rgb(0, 0, 0)`
  or `"transparent"`): it uses the default color.
- `imageFormat` is the default format of `toDataURL`, used when the options of the call have no `format`
  (it was not used in 0.5.x, #39).
- `fromJSON()` starts the undo history again with the loaded objects and applies the tool configuration to
  them, so for example they cannot be selected while a drawing tool is active.
- `toJSON()` is typed as an object. The declaration file of 0.5.x said string, the value was always an
  object.
- Every tool falls back to line width 1, color black and fill `"transparent"` when the properties are
  not set.
- Because of fabric 7, the JSON returned by `toJSON()` and `clear()` has the fabric 7 format: the
  `type` of each object is PascalCase (`"Rect"`, `"IText"`), there is a `version` field, and numbers are
  rounded to 4 decimals. JSON saved by 0.5.x still loads with `fromJSON()`, `value` and `defaultValue`
  (the showcase sample data is JSON saved by 0.5.x). JSON saved by 1.0.0 does not load in 0.5.x. The
  `type` of live objects, as seen in the event callbacks, is unchanged, except `ActiveSelection`, which
  is now `activeselection`.
- Undoing a modification restores the values to a precision of 1e-4.
- The Pencil and Highlighter paths have a center origin, so their `left` and `top` are the center of the
  path. They are drawn the same, and a stroke now includes its last point.
- `addImg()` with a URL that cannot be loaded adds nothing and does not call `onObjectAdded`. In 0.5.x it
  added an empty image object.
- Objects added by `copy()`, `paste()`, and by loading a value appear a few microtasks after the call or
  the 100 ms timer. Tests that use fake timers need to flush promises.

### Fixed

- The package no longer requires `jsdom` at runtime. The 0.5.1 bundle did, and through it `fs`,
  `acorn`, `parse5`, `whatwg-url` and `tough-cookie`, which broke builds and production bundles with
  errors such as `Can't resolve 'jsdom'` and `Cannot find module 'fs'` (#56, #61, #66, #88, #118, #119,
  #129, #172).
- `lineColor`, `lineWidth` and `fillColor` changes apply right away. In 0.5.x they were applied only
  after the tool changed (#114).
- `backgroundColor` is applied when the component mounts and when the property changes (#87).
- Undo, then modify an object, then undo again, restores the right state.
- Redo of `removeSelected()` removes the objects again.
- `removeSelected()` leaves the selection first, so the objects keep their own position.
- `copy()` without a selection and `paste()` without a copied object do nothing.
- `addText()` uses the `left` and `top` options when they are given. The text is centered otherwise.
- `clear()` and `fromJSON()` keep the `backgroundColor` property (clearing a canvas dropped the background).
- The canvas is not resized when its container has no size (hidden, or no layout), which collapsed the
  objects.
- Unmounting clears the pending timers (`fromJSON`, `onChange`) and disposes the canvas, so no callback
  runs on a disposed canvas.
- `undo()` does nothing when there is nothing to undo. In 0.5.x it threw an error.
- `enableTouchScroll()` and `disableTouchScroll()` also set the `touch-action` style of the canvas, as
  fabric reads the flag only when it creates the canvas. In 0.5.x the flag changed and the browser
  kept blocking the scroll.
- The Rectangle and RectangleLabel tools follow the pointer when dragging in every direction.
- The Arrow tool no longer adds the previous arrow again on a mouse up that follows a finished arrow.
- The Pencil tool uses the default cursor, not the crosshair of fabric (#181).
- `setBackgroundFromDataUrl()` with `stretched`, or with `stretchedX` and `stretchedY` together, fills the
  canvas on both axes. They kept the proportions of the image, so the height fit undid the width fit
  (#173).
- Three wrong entries of the color name table used by the Highlighter are corrected.

### Known limitations

These behaviors of 0.5.x are kept.

- `opacity` is accepted and not applied. It had no effect in 0.5.x either.
- `onChange` is called 10 ms after every mouse up and mouse out, whether or not the drawing changed
  (#80). It is also called after `undo()`, `redo()` and when a value is loaded.
- `undoSteps` keeps one step more than its value: `undoSteps + 1` actions can be undone. It is read when
  the component mounts.
- Drawing an arrow records undo steps that have no visible effect.
- Undoing the move of a line puts the line at 0,0, and redo leaves it there. Undoing the move of the
  rectangle of a RectangleLabel restores a width and a height of 0. Both happen in 0.5.x too.
- `forceValue` loads `value` on every update of the component, so a parent that re-renders often loads
  it often.
- Calling a method of the component before it is mounted throws.

## 0.5.x

The `0.5.2` to `0.5.6` versions were set in `package.json` on the main branch and have no git tags.
They are not on npm under the name `react-sketch`, whose latest version is 0.5.1. From December 2019 to
November 2020 the package name in `package.json` was `@tarik.djurdjevic/react-sketch`, it is
`react-sketch` again since 2020-11-14.

- **0.5.2 to 0.5.6** (January 2019 to April 2021, unreleased)
  - New features
    - TypeScript declarations (`types/index.d.ts`), with the `Tools` types (thanks @karlvr)
    - `hasSelection()` and `clearSelection()` (thanks @karlvr)
    - `setBackgroundFromDataUrl` options `stretched`, `stretchedX` and `stretchedY`, and a fix for the
      stretching of the background image (thanks @maxaggedon)
    - Arrow tool (thanks @clavierpaul)
    - Highlighter tool
    - Rectangle with label tool and default tool, which disables any change of the objects (thanks
      @tarik-djurdjevic)
    - Callbacks `onObjectAdded`, `onObjectModified`, `onObjectRemoved`, `onObjectMoving`,
      `onObjectScaling`, `onObjectRotating`, `onMouseDown`, `onMouseMove`, `onMouseUp` and `onMouseOut`
    - The `tool` property accepts `null`, and it is the default
    - Images are loaded with CORS support (`crossOrigin`)
    - Polyfill for `Object.assign`, for Internet Explorer 11
  - Fixes
    - The webpack externals configuration of the library build is removed (#56)
    - The default of `widthCorrection` is 0, it was 2
  - Other
    - Upgraded to fabric 3.5
    - The tools are organized in one folder per tool, the code is formatted with Prettier
    - Code of conduct added
- **0.5.1** (2018-12-13) Fixes
  - `NODE_ENV` is set properly for the library build, react-hot-loader is no longer bundled (#49)
- **0.5.0** (2018-11-29) New features and fixes
  - New features
    - `addText` to add a text to the canvas
    - `removeSelected` to remove the selected objects
    - `copy` and `paste` of the selected objects
  - Fixes
    - `backgroundColor` when the initial value was not set
  - Other
    - Upgraded to React 16.6, fabric 2.4, webpack 4 and Babel 7, Jest for the tests

## 0.4.x

- **0.4.4** (2018-02-06) and **0.4.2** (2018-02-02) Maintenance releases
  - Upgraded libraries (#26), fix for issue #29

- **0.4.0** New Features and fixes
  - Fixes
    - Upgraded to latest packages (thanks @fjogeleit)
    - Fix for undo/redo (thanks @pomelyu)
    - Issue #9 fixed
    - Issue #10 and #15 you can no longer give dataUrl as value only as background image and/or by adding
      the image as an object
  - Breaking Changes
    - `data` and `dataType` properties have been replaced with `value` and `defaultValue` to be able to
      use the component as controlled component
    - node support of 6, 7 and 8
  - New Features
    - ability to add an image as object

## Older versions

- **0.3.0** New Features and fixes
  - HOT Deploy fixed
  - Added selection of background Color
  - Added selection of a background image
  - Fixing canUndo button
- **0.2.13** Maintenance release
  - Upgrading packages
  - performing required changes for webpack v2.x
- **0.2.7** New Functionality and bug fixes
  - Zoom In/Out functionality of drawing
  - Upgrading to latest package versions
- **0.2.6** Bug fixes and performance improvements
- **0.2.5** Upgrading to latest libraries and bug fixes
  - Major
    - React 15.1.0
    - Fabric 1.6.2
  - Bug fixes and performance improvements
  - exposing disable/enable Scroll for tablets and touch devices
- **0.2.4** Maintenance Release
- **0.2.3** Upgrading to latest libraries
  - Major
    - React 15.0.1
    - Fabric 1.6.0
  - Other
    - babel
    - react-color
    - etc.
- **0.2.2** Minor bug fixes and improvements release
- **0.2.1** Bundling fabric to the library, to avoid complexity by adding it as external dependency
- **0.2.0** Adding FabricJS as the core of the sketch field
- **0.1.1** Adding support for touch events
- **0.1.0** Initial release
