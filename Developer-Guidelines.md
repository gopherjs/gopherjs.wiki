This page provides guidelines for developers working on GopherJS and its [related projects](https://github.com/gopherjs). It may also serve as a list of recommendations for developers of GopherJS libraries and JavaScript bindings, such as those found [here](https://github.com/gopherjs/gopherjs/wiki/bindings).

This document is evolving and changing as new decisions are made. If you have a question not answered here, please [create an issue](https://github.com/gopherjs/gopherjs/issues/new).

### Style

GopherJS aims to follow the Go style, as described in [Effective Go](https://golang.org/doc/effective_go.html) and [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments). All new code should follow those rules. There should be no `golint` or `go vet` issues. Only exception is if editing existing code that doesn't yet follow Go style, it's acceptable to leave style change out of scope.

See [this discussion](https://github.com/gopherjs/gopherjs/pull/328#r42312962).

### ECMAScript compatibility

At this time, GopherJS only uses ECMAScript 5 features.

> Usually when you use ES6 features you have a compiler like Babel + polyfills to make it compatible with older browsers. Obviously that's not an option for GopherJS. I don't want to sacrifice compatibility just for some nicer syntax in generated files. If you find some major performance gain, then we can talk about it. Otherwise I'd like to stick with widely supported features.

See [issue #320](https://github.com/gopherjs/gopherjs/issues/320#issuecomment-146468041).