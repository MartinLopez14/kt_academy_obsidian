The purpose of CoroutineScope is to build a relationship between coroutines. Each async coroutine is started on a scope and hence becomes a child of that scope. Each coroutine provides its own scope.

`CoroutineScope(Job())` is a factory function that creates a CoroutineScope object. 

We can also include a [[Dispatchers|Dispatcher]] in the function:

```kotlin
CoroutineScope(Job() + Dispatchers.IO)
```

as well as a [[CoroutineExceptionHandler]]

```kotlin
val handler  = 
	CoroutineExceptionHandler { context, throwable ->
        println(context.requestId + throwable.message)
	}

CoroutineScope(Job() + Dispatchers.IO + handler)
```

Remember if we run something like

```kotlin
fun normalFunction() {
	CoroutineScope(Dispatchers.Default).launch {
		runSomeCode()
	}
	doWork()
}
```

The coroutine is a fire-and-forget operation as it has no parent and is not blocking so doWork() doesnt wait for the coroutine to finish. 