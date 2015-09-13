## Bindings to JavaScript

- AngularJS: [github.com/gopherjs/go-angularjs](https://github.com/gopherjs/go-angularjs)
- D3: [github.com/iansmith/d3](https://github.com/iansmith/d3)
- DOM: [honnef.co/go/js/dom](http://honnef.co/go/js/dom)
- jQuery: [github.com/gopherjs/jquery](https://github.com/gopherjs/jquery)
- JS Builtins: [github.com/gopherjs/jsbuiltin](https://github.com/gopherjs/jsbuiltin)
- JS console: [honnef.co/go/js/console](http://honnef.co/go/js/console)
- localStorage: [github.com/go-humble/locstor](https://github.com/go-humble/locstor)
- WebGL: [github.com/gopherjs/webgl](https://github.com/gopherjs/webgl)
- WebSocket: [github.com/gopherjs/websocket](https://github.com/gopherjs/websocket)
- XHR: [honnef.co/go/js/xhr](http://honnef.co/go/js/xhr)
- Chrome API [github.com/fabioberger/chrome](https://github.com/fabioberger/chrome)
- KnockoutJS: [github.com/mibitzi/gopherjs-ko](https://github.com/mibitzi/gopherjs-ko)
- QUnit: [github.com/rusco/qunit](https://github.com/rusco/qunit)

## Isomorphic Libraries

These libraries expose the same API for native architectures (`386`, `amd64`, `arm`) and `js` architecture. Using them allows writing isomorphic Go code (same Go code that can run in backend and frontend).

- OpenGL ES-like unified API: [github.com/goxjs/gl](https://github.com/goxjs/gl)
- GLFW: [github.com/goxjs/glfw](https://github.com/goxjs/glfw)
- WebSocket client: [github.com/goxjs/websocket](https://github.com/goxjs/websocket)

## Frameworks using GopherJS

- Wade: [github.com/gowade/wade](https://github.com/gowade/wade)

## Utility functions

- [`jsutil.Wrap`](https://godoc.org/github.com/shurcooL/go/gopherjs_http/jsutil#Wrap): `Wrap` returns a wrapper func that handles the conversion from native JavaScript `js.Object` parameters to other types. For details see [issue 93 (comment)](https://github.com/gopherjs/gopherjs/issues/93#issuecomment-55475785).