Some gotchas to not forget when interacting with JavaScript:

-	Callbacks from external JavaScript code into Go code can never be blocking.
	-	See last paragraph of https://github.com/gopherjs/gopherjs#goroutines.
-	JavaScript struct field tags don't print correctly (due to reflection) unless accessed directly.
	-	For example `fmt.Println(s)` produces unexpected results versus `fmt.Println(s.Foo)`.
	-	See issue [#141](https://github.com/gopherjs/gopherjs/issues/141).
