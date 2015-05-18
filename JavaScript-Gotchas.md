Some gotchas to not forget when interacting with JavaScript:

-	Callbacks from external JavaScript code into Go code can never be blocking.
	-	See last paragraph of https://github.com/gopherjs/gopherjs#goroutines.
