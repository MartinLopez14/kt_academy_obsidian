
Flows exceptions behave like normal suspending functions. If an exception happens, all remaining code in the function gets skipped and the exceptions throws out of the function.

```kotlin
suspend fun main ( {
	flow { 
		emit(1)
		emit(2)
		throw RuntimeException("Error in flow") 
		emit(3)
	}
	.map { value → 
		value * value
	}
	.collect { value →
		println("Value: $value")
	}
}
// Value: 1
// Value: 4
// (exception)
```

Here we get through the first two elements and collect them, then the exception is thrown and the last element gets skipped because of that.

In suspending functions, we can stop exceptions from propagating by catching them. The same applies to flows, but we have a couple of functions that help us with that. The most important ones are catch and retry.

# catch

Simplest way to catch exceptions in a flow is by using `catch`. It catches all exceptions that happen upstream of it. The upstream flow is already closed so that it won't emit any new values. However, the catch can handle this exception and still emit new values downstream.

```kotlin
val flow = flow {
	emit(1)
	emit(2)
	throw RuntimeException("Failed")
	emit(3)
}

runBlocking {
	flow
	.onEach { println(it }
	.catch { println("caught $it") }
	.collect {println("Collected $it") }
}

// 1
// Collected 1
// 2
// Collected 2
// caught java.lang.RuntimeException: Failed
```

*Exceptions are not like normal values, they are more like a completion signal* hence why 3 doesnt print above and neither does the exception go through the forEach and get printed.  

catch only reacts to exceptions thrown upstream (you can imagine that the exception needs to be caught as it flows down). It won't catch exceptions thrown downstream, for example, in onEach:

```kotlin
suspend fun main() {
	flowOf (1, 2, 3)
	.catch { println("Caught $it") }
	.onEach {
		if (it = 2) throw MyError ()
		println("Got $it")
	}
	.collect { println("Collected $it") }
}
// Got 1
// Collected 1
// (exception)
```

`catch` is usually used either at very end of a flow stream or near the beginning to catch errors and continue flow with some default data:

```kotlin

newsFlow()
.onEach { view. showNews(it) }
.onStart { showProgressBar() }
.onCompletion { hideProgressBar() }
.catch {view. handleError(it) }
.launchIn(viewModelScope)


newsFlow()
.catch { emit(emptyList()) }
.onEach { view. showNews(it) }
.onStart { showProgressBar() }
.onCompletion { hideProgressBar() }

.launchIn(viewModelScope)
```

# retry

once an exception flows through a flow, it is closed and cannot emit any new values. However, every operation stores a reference to the builder used to initiate upstream flow, and this builder can be called again to restart it. This is what the `retry` and `retryWhen` operators do. It catches exceptions from upstream and, if it decides to retry, calls the upstream builder again to initiate a new flow.

## retryWhen

`retryWhen` retries based on a predicate that gets the exception and the amount of attempts so far. If it returns true it retries, otherwise it throws the exception downstream.

```kotlin
fun observeTrades() = client.observeTrades() // api connection retrying
.retryWhen { e, attempt →
	delay(100 * attempt)
	log.error(e) { "Error for $config" }
	e is ApiException && e.code !in 400..499
}
```

retry uses retryWhen under the hood but is simplified as you only need to pass the amount of times you want to retry and the predicate for deciding when to retry. So for example if you only want to retry 3 times and only on IOExceptions:

```kotlin
flow.onEach {attemptConnection()}
	.retry(3) { it is IOException }
```

So in summary, `retryWhen` makes the exception and attempt number for more control. retry is a `convenience` method where you pass number of wanted attempts and predicate for deciding when to retry.

Here is a visual of catch and retry in practice  

![[flow_exceptions_flow.png]]

