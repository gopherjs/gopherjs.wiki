## Bindings to JavaScript

- AngularJS: [github.com/wvell/go-angularjs](https://github.com/wvell/go-angularjs)
- Chrome API: [github.com/fabioberger/chrome](https://github.com/fabioberger/chrome)
- Cordova: [github.com/jaracil/goco](https://github.com/jaracil/goco)
- D3: [github.com/iansmith/d3](https://github.com/iansmith/d3)
- DOM: [honnef.co/go/js/dom](http://honnef.co/go/js/dom)
- Canvas: [github.com/oskca/gopherjs-canvas](https://github.com/oskca/gopherjs-canvas)
- VueJS:
  - [github.com/oskca/gopherjs-vue](https://github.com/oskca/gopherjs-vue)
  - [github.com/huckridgesw/hvue](https://github.com/HuckRidgeSW/hvue)
- Electron: [github.com/oskca/gopherjs-electron](https://github.com/oskca/gopherjs-electron)
- EventSource (Server-Sent Events): [github.com/gopherjs/eventsource](https://godoc.org/github.com/gopherjs/eventsource)
- Frappé Charts: [github.com/cnguy/gopherjs-frappe-charts](https://github.com/cnguy/gopherjs-frappe-charts)
- jQuery: [github.com/gopherjs/jquery](https://github.com/gopherjs/jquery)
- JS Builtins: [github.com/gopherjs/jsbuiltin](https://github.com/gopherjs/jsbuiltin)
- JS console: [honnef.co/go/js/console](http://honnef.co/go/js/console)
- Polymer: [code.palmstonegames.com/polymer](https://github.com/PalmStoneGames/polymer)
- React: 
  - [github.com/rocketlaunchr/react](https://github.com/rocketlaunchr/react)
  - [github.com/bep/gr](https://github.com/bep/gr)
  - [myitcv.io/react](https://godoc.org/myitcv.io/react)
- LevelUP: [https://github.com/fiatjaf/levelup-js](https://github.com/fiatjaf/levelup-js) (isomorphic with https://github.com/fiatjaf/levelup)
- localStorage: [github.com/go-humble/locstor](https://github.com/go-humble/locstor)
- PouchDB: [github.com/flimzy/kivik](https://github.com/flimzy/kivik)
- QUnit: [github.com/rusco/qunit](https://github.com/rusco/qunit)
- SQL.js (SQLite3 in the browser): [github.com/flimzy/go-sql.js](https://github.com/flimzy/go-sql.js)
- WebGL: [github.com/gopherjs/webgl](https://github.com/gopherjs/webgl)
- Three.js: 
  - [github.com/soypat/three](https://github.com/soypat/three)
  - Outdated: [github.com/Lngramos/three](https://github.com/Lngramos/three)
- WebSocket: [github.com/gopherjs/websocket](https://github.com/gopherjs/websocket)
- XHR:
  - [github.com/rocketlaunchr/gopherjs-xhr](https://github.com/rocketlaunchr/gopherjs-xhr) (idiomatic Go)
  - [honnef.co/go/js/xhr](http://honnef.co/go/js/xhr)
- Mithril: [github.com/danverbraganza/go-mithril](https://github.com/danverbraganza/go-mithril)
- Ace ([ace.c9.io](https://ace.c9.io/)): [maunium.net/go/gopher-ace](https://maunium.net/go/gopher-ace)
- Mousetrap: [maunium.net/go/gopher-mousetrap](https://maunium.net/go/gopher-mousetrap)
- LeafletJS: [github.com/ctessum/go-leaflet](https://github.com/ctessum/go-leaflet)
- gotalk: [github.com/Archs/js/gotalk](https://github.com/Archs/js/tree/master/gotalk)
- ProtobufJS and gRPC Web: [github.com/johanbrandhorst/protobuf](https://github.com/johanbrandhorst/protobuf)

## Isomorphic Libraries

These libraries expose the same API for native architectures (`386`, `amd64`, `arm`) and `js` architecture. Using them allows writing isomorphic Go code (same Go code that can run in backend and frontend).

- GLFW: [github.com/goxjs/glfw](https://github.com/goxjs/glfw)
- OpenGL ES-like unified API: [github.com/goxjs/gl](https://github.com/goxjs/gl)
- WebSocket client: [github.com/goxjs/websocket](https://github.com/goxjs/websocket)

## Frameworks using GopherJS

- Vecty: [github.com/gopherjs/vecty](https://github.com/gopherjs/vecty)

## Utility functions

- [`jsutil.Wrap`](https://godoc.org/github.com/shurcooL/go/gopherjs_http/jsutil#Wrap): `Wrap` returns a wrapper func that handles the conversion from native JavaScript `js.Object` parameters to other types. For details see [issue 93 (comment)](https://github.com/gopherjs/gopherjs/issues/93#issuecomment-55475785).
- [Promise](https://godoc.org/github.com/augustoroman/promise):  A Promises/A+ implementation in Go that allows easily exposing idiomatic synchronous Go code to JS by returning a promise.