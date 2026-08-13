Suspend functions are not coroutines.

They are functions that can suspend the coroutine calling them. That means suspending functions must be called from a coroutine or another suspending function. You cannot call suspending functions from a regular function. 
A suspending main function also needs a coroutine, but Kotlin provides special support for it; under the hood, it is wrapped in a coroutine builder.

delay(100) is a supend function.

They are synchronous by nature, so if we defined a suspoend function with a delay inside of it, it would behave like if we inlined it. 

```kotlin
suspend fun someWork() {
	delay (1000)
	println("Done")
}

suspend fun main() {
	println("Before")
	someWork)
	someWork()
	someWork()
	println("After")
}
// Before
// (1 sec)
// Done
// (1 sec)
// Done
// (1 sec)
// Done
// After
```

bidRequestDiscardedTmaxExpiredGroup
bidRequestDiscardedDspTimeConstraintGroup
