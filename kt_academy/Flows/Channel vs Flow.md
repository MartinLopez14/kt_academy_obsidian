Channels and Flows can be made in similar ways

```kotlin
val channel = produce {
	while (true) {
		val x = computeNextValue()
		send(x)
	}
}

val flow = flow {
	while (true) {
		val x = computeNextValue(
		emit(x)
	}
}
```

but their behaviour is vastly different.

```kotlin
private fun makeChannel() = produce {
	println( "Channel started")
	for (i in 1..2) {
		delay(1000)
		send(i)
	}
}

suspend fun main() = coroutineScope {
	val channel = makeChannel()
	
	delay (1000)
	println( "Calling channel...")
	for (value in channel) {
		println(value)
	}
	println("Consuming again..")
	for (value in channel) {
		println(value)
	}
}

// Channel started
// (1 sec)
// Calling channel..
// 1
// (1 sec)
// 2
// Consuming Again

```

Channels are Hot so they immediately start and the produce function is a Coroutine Builder , hence why the "Channel Started" prints immediately and we can also see their is no delay between "Calling Channel" and printing "1" as both the delays in the main function and in the channel are suspended at the same time.

Also the second iteration on the channel after "Consuming Again" doesnt print anything because the channel is already empty and closed.

The same implementation for a Flow behaves very different:

```kotlin
private fun makeFlow() = flow {
	println( "Flow started")
	for (i in 1..2) {
		delay(1000)
		emit(i)
	}
}

suspend fun main() = coroutineScope {
	val flow = makeFlow()
	
	delay (1000)
	println( "Calling flow...")
	flow.collect { println(it) }
	println("Consuming again..")
	flow.collect { println(it) }
}

// (1 sec)
// Calling fLow...
// Flow started
// (1 sec)
// 1
// (1 sec)
// 2

// Consuming again...
// Flow started
// (1 sec)
// 1
// (1 sec)
// 2

```

Flow is COLD, so the flow doesnt start until its demanded by the collect. Hence why the delay and "Calling Flow" are printed followed by the flows first delay and then "Flow Started"

This means flow function is a not a coroutine builder, its ust a defintion of how elemnts should be produced. Flow is just a bunch of of suspending functions calling suspending functions. So suspending collect() under the hood calls suspending body from the flow builder. When this expression calls emit, it calls the lambda expression specified when collect was called. This is how it works. Each terminal operation on a flow starts processing from scratch.



