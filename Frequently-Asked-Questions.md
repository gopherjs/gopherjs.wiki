## Code Size

#### Why is GopherJS generated code so big?

GopherJS reimpliments most of the Go runtime in Javascript, so that's a start.  A lot of things import the `fmt` and `reflect` packages, which represents a sizable chunk of code. In general, GopherJS code is so large for reasons similar to the reason Go executables are so large: they're statically linked. In the Go case, literally; in the GopherJS case, metaphorically speaking, but the idea is similar.

#### What can I do to reduce the downloaded code size, or ameliorate the cost of downloading so much code?

- Follow these [performance tips](https://github.com/gopherjs/gopherjs#performance-tips)
- Try not to import packages you don't really need, like `fmt`.
- Check out [jsgo.io](https://github.com/dave/jsgo), which splits up GopherJS code into per-package files that are cached behind a CDN, essentially making GopherJS code non-monolithic / non-"statically linked", and increasing the likelihood and usefulness of caching at the package level.

#### Why not implement a tree-shaker / dead code eliminator?

We do!  But that's both harder than it sounds, and not as useful as it sounds.  "It's hard to dead code eliminate in Go in the presence of the `reflect` package. You can call arbitrary methods on types at runtime, for example.  And importing pretty much anything ends up importing `reflect`." -- [@Zeebo](https://gophers.slack.com/archives/C039C0R2T/p1524930721000078)  "Even in the absence of reflection, interfaces make it hard to prove what methods can safely be eliminated." -- [@myitcv](https://gophers.slack.com/archives/C039C0R2T/p1524934476000027)