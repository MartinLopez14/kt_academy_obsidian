The most basic way to create a flow is using the flow builder. It defines a suspending lambda expression that is executed when collect is called. Inside this lambda expression, we can use emit that calls a suspending lambda expression from the collect method.

```kotlin
val f1: Flow<Int> = flow {
	for (i in 1..3) {
		delay(1000) // simulate some work
		emit(i) // emit the value
	}
}
```

Theres other builders too like:

```kotlin
val f1 = flowOf(1, 2, 3)
val f2 = listOf(1, 2, 3).asFlow()
```

which just use the flow builder under the hood.

also there is channelFlow and callbackFlow builders too TODO.

# Flow Functions

Flow functions build off the basic flow builder adding some actions at different points of the flow lifecycle. 

## Flow Transformations

Transformations happen before each emit.

Flow has similar transformations as collections. for example here is map:

```kotlin
fun <T, R> Flow<T>.map(transformation: suspend (T) → R): Flow<R> = flow {
	collect {
		emit(transformation(it))
	}
}

listOf(1, 2, 3).asFlow().map { it * 2 }.collect { print(it) }
// 2
// 4
// 6
```

its creates a new flow which collects from the original flow and emits onto the new flow.

Similar also is `filter` which just checks element on the predicate before emitting. 

There is also `filterIsInstance<T>` which checks element is of type T before emitting.


## Lifecycle Functions

`forEach` performs an action on each element before emitting

```kotlin
fun <T> Flow<T>.onEachaction: suspend (T) → Unit: Flow<T>= flow {
	collect {
		action(it)
		emit(it)
	}
}

suspend fun main () {
	flowOf("A", "B", "C")
	.onEach { delay(1000) }
	.collect { println(it) }
}
// (1 sec)
// A
// (1 sec)
// B
// (1 sec)
// C
```

`onStart`calls an action when the flow starts, before the first emit. 

```kotlin
fun <T> FLow<T>.onStart(
	action: suspend FlowCollector<T>. → Unit
): Flow<T> = flow {
	action()
	collect {
		emit(it)
	}
}
```

`onCompletion` calls the action when the flow ends

```kotlin
fun <T> FLow<T>. onCompletion(
	action: suspend FlowCollector<T>. → Unit
): Flow<T> = flow {
	try {
		collect {
			emit(it)
		}
	}
	finally {
		action ()
	}
}
```


# flowOn

We can change the coroutineContext that we pass to the flow.`flowOn` is used for that. flowOn only changes the context for the operations above it in the flow processing.

```kotlin

suspend fun present (place: String, message: String) {
	val ctx = coroutineContext
	val name = ctx [CoroutineNamel?. name
	println(" [$name| $message on $place")
}
fun messagesFLow(): Flow<String> = flow {
	present ("fLow builder", "Message")
	emit ("Message")
}

suspend fun main () {
	val users = messagesFLow()
	withContext(CoroutineName("Name1")) {
		users
			.flowon (CoroutineName ("Name3"))
			.onEach { present("onEach"it }
			.flowon (CoroutineName ("Name2"))
			.collect {present("collect"it }
	}
// [Name3] Message on flow builder
// [Name2] Message on onEach
// [Namel] Message on collect
```

Youd usually use this to change the dispatcher, and its ususally the last operation on the flow so all operations are affected.

# launchIn

if we want to start a slow asynchronously, we would need to start a coroutine and call collect inside it. We can simplify that by running launchIn on the flow.

```kotlin
fun <T> Flow<T>.launchIn(scope: CoroutineScope): Job = scope.launch {
	collect()
}
```

# Terminal Functions

There are many ways to collect a flow, which are all implemented using the collect method underneath.

`toList`  collects and adds all elements to a list. There also `toSet` and other collections we can implement.

There are also `fold` and `reduce` which are used to accumulate inside the collect. fold and reduce are the same except for fold takes an initial value, reduce uses the first element as the initial value.

```kotlin
val flow = flowof (1, 2, 3, 4)
val res3: Int = flow.fold(0) { acc, i → acc + i } // suspending function
println(res3) // 10
val res4: Int = flow.fold(1) {acc, i → acc *i} // suspending function
println(res4) // 24

val res4: Int = flow.reduce {acc, i → acc *i} // suspending function
println(res4) // 24
```

