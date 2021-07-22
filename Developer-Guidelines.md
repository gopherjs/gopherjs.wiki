This page provides guidelines for developers working on GopherJS and its [related projects](https://github.com/gopherjs). It may also serve as a list of recommendations for developers of GopherJS libraries and JavaScript bindings, such as those found [here](https://github.com/gopherjs/gopherjs/wiki/bindings).

This document is evolving and changing as new decisions are made. If you have a question not answered here, please [create an issue](https://github.com/gopherjs/gopherjs/issues/new).

### Guidelines for merging PRs

_Note: These are the effective rules as they've been implemented since push access was granted beyond just the project creator (Richard). The health and future of the GopherJS project is being discussed in [issue 894](https://github.com/gopherjs/gopherjs/issues/894), which may result in these guidelines being modified._

As of 2021/01/31, the list of people that have write access to the GopherJS repository includes:

- **@flimzy**
- **@myitcv**
- **@hajimehoshi**
- **@dmitshur**
- **@neelance**

These people have access to leave a +2 (LGTM) review and merge PRs.

A PR may be merged after going through a code review and getting one +2 review from one of the people with +2 access. A code change may be pushed directly to master without going through code review, but it's preferable to avoid this whenever possible (use your best judgement). It is always okay to revert a breaking change without waiting for code review.

### Acceptable PRs

PRs should keep GopherJS functional (generally this means keeping the CI green), not break existing users in huge ways (minor changes to broken things are okay), and try to keep the codebase as simple and easy to maintain (instead of adding complexity and dependencies).

Changes that significantly modify functionality are expected to be discussed in an issue first, looking for an agreement from people with +2 access, before sending a PR for code review.

Please keep in mind that people who are able to review PRs have limited bandwidth. If your PR isn't getting attention, please see [issue 894](https://github.com/gopherjs/gopherjs/issues/894).

### Code style

GopherJS aims to follow the Go style, as described in [Effective Go](https://golang.org/doc/effective_go.html) and [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments). All new code should follow those rules. There should be no `golint` or `go vet` issues. Only exception is if editing existing code that doesn't yet follow Go style, it's acceptable to leave style change out of scope.

See [this discussion](https://github.com/gopherjs/gopherjs/pull/328#r42312962).

### Code generation ###

GopherJS relies on standard `//go:generate` directives to generate code. Running  
`go generate github.com/gopherjs/gopherjs/... && go install -v github.com/gopherjs/gopherjs`  
should regenerate all packages and reinstall `gopherjs`. You may need extra dependencies for generation:

```
npm install uglifyjs
go get -u github.com/shurcooL/vfsgen/cmd/vfsgendev
go get -u github.com/shurcooL/httpfs/filter
```

Currently, `./compiler/natives` package is generated to statically embed the contents of its [src](https://github.com/gopherjs/gopherjs/tree/master/compiler/natives/src) subdirectory. If you're changing its contents, you'll need to regenerate that package for it to take effect.

Alternatively, for rapid development, you may build with `gopherjsdev` build tag:  
`go install -v -tags=gopherjsdev github.com/gopherjs/gopherjs`  
(and `touch $GOPATH/bin/gopherjs` so stale GOPATH/pkg/*_js files get rebuilt).  
That way, the [`natives.FS` filesystem](https://godoc.org/github.com/gopherjs/gopherjs/compiler/natives#FS) will read directly from disk. Read [here](https://github.com/shurcooL/vfsgen#go-generate-usage) for more information on `gopherjsdev` build tag mode (note that `dev` build tag isn't used to avoid overlap with users' projects, see https://github.com/gopherjs/gopherjs/issues/645).

If your pull request contains changes to that package, it should include the regenerated files.

### Versions

Up to GopherJS 1.12-3, GopherJS loosely followed upstream Go's versioning scheme. Specifically, GopherJS borrowed the upstream major & minor versions, and applied its own patch version with a `-X` suffix.  It was assumed that GopherJS X.Y was compatible with all versions of Go X.Y.??.

Starting with GopherJS 1.12-3 +1, we're using a new versioning schema, which separates GopherJS versions from Go versions. This is to make it clear when GopherJS tooling is updated, irrespective of the supported version of Go. The new versioning schema is simply:

`<gopherjs semver>+go<ver>`

To demonstrate, GopherJS version `1.12-3` becomes `1.12.3+go1.12`. If/when a breaking change is made to GopherJS, the GopherJS version may increment, regardless of whether the supported Go version increments. I.e we may have `2.0.0+go1.12`.  Likewise, the Go support may increment, without any breaking changes, leading to something like: `1.13.0+go1.16`.

### ECMAScript compatibility

At this time, GopherJS only uses ECMAScript 5 features.

> Usually when you use ES6 features you have a compiler like Babel + polyfills to make it compatible with older browsers. Obviously that's not an option for GopherJS. I don't want to sacrifice compatibility just for some nicer syntax in generated files. If you find some major performance gain, then we can talk about it. Otherwise I'd like to stick with widely supported features.

See [issue #320](https://github.com/gopherjs/gopherjs/issues/320#issuecomment-146468041).