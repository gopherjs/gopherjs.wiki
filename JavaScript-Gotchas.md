Some gotchas to not forget when interacting with JavaScript:

- Callbacks from external JavaScript code into Go code can never be blocking.
    - See last paragraph of https://github.com/gopherjs/gopherjs#goroutines.

Some gotchas when writing Go for transpilation:

- The `fmt` library is very large, so excluding it from your codebase can drastically reduce JS size.
    - There is a package in-progress for the purposes of avoiding `fmt`: [`fmtless`](https://github.com/cathalgarvey/fmtless)
    - Beware of dependencies that import fmt; in Go 1.6, this includes `encoding/json` (though [this may change](https://github.com/golang/go/issues/15583))
    - Don't use `fmt.Errorf`, use `errors.New`.
    - Don't use `fmt.Sprintf`, use `strconv`.
    - Don't use `fmt.Println`, use `println` (which gopherjs converts to `console.log`)
- For making HTTP requests, don't use `net/http`, as importing this will also compile-in the entire TLS stack! Use [GopherJS bindings to XmlHTTPRequest](honnef.co/go/js/xhr) instead. For code that'll be compiled either to Go or JS, use a function that's constrained by build tags, so in JS it uses XHR and in Go it uses net/http.
- The built-in `encoding/json` library can add a lot of bloat. If you only need to *unmarshal* JSON, use [`github.com/cathalgarvey/fmtless/encoding/json`](https://github.com/cathalgarvey/fmtless/encoding/json), which can save a lot of space. This may change if [`encoding/json` stops importing `fmt`](https://github.com/golang/go/issues/15583).