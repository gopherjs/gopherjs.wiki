This page provides guidelines for developers working on GopherJS and its [related projects](https://github.com/gopherjs). It may also serve as a list of recommendations for developers of GopherJS libraries and JavaScript bindings, such as those found [here](https://github.com/gopherjs/gopherjs/wiki/bindings).

This document is evolving and changing as new decisions are made. If you have a question not answered here, please [create an issue](https://github.com/gopherjs/gopherjs/issues/new).

### General coding style

All code should conform to the `go fmt` command (and in fact, failure to do so will result in the automated test suite failing if you submit a PR).

Further, we want our code to follow official Go guidelines with regard to documentation, variable names, etc. See [this discussion](https://github.com/gopherjs/gopherjs/pull/328#discussion_r42315597).

### ECMAScript compatibility

At this time, GopherJS only uses ECMAScript 5 features.

> Usually when you use ES6 features you have a compiler like Babel + polyfills to make it compatible with older browsers. Obviously that's not an option for GopherJS. I don't want to sacrifice compatibility just for some nicer syntax in generated files. If you find some major performance gain, then we can talk about it. Otherwise I'd like to stick with widely supported features.

See [issue #320](https://github.com/gopherjs/gopherjs/issues/320#issuecomment-146468041).