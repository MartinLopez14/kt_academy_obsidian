Sometimes its useful to define default behaviour for all uncaught exceptions.

The CoroutineExceptionHandler can be created to do this. It does not stop the exception propogating. It is invoked with the context of the coroutine and the exception that was thrown.

```kotlin
fun main(): Unit = runBlocking {

	val handler =
		CoroutineExceptionHandler { ctx, exception →
			println("Caught $exception")
		}
		
	val scope = CoroutineScope(SupervisorJob) + handler)
	scope. launch {
		delay(1000)
		throw Error("Some error")
	}
	scope. launch {
		delay(2000)
		println("Will be printed")
	}

	delay (3000)
}
// Caught java.lang.Error: Some error
//l Will be printed
```

The Handler can be handy to enrich logging and better track uncaught exceptions.



CoroutineExceptionHandler is not called on `async` coroutine that throws exception but is never awaited. If we dont call await we wont run the exception handler.