Some gotchas to not forget when interacting with JavaScript:

-	Callbacks from external JavaScript code into Go code can never be blocking.
	-	See last paragraph of https://github.com/gopherjs/gopherjs#goroutines.
-	JavaScript struct field tags only work when fields are accessed directly.
	-	See issue [#141](https://github.com/gopherjs/gopherjs/issues/141).
