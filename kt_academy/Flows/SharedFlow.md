If you need multiple coorutines to use the same data you may use a SharedFlow.

SharedFlow is a hot flow. which means producers and consumers arent connected. 

# MutableSharedFlow 

The simplest way to create a SharedFlow is to use MutableSharedFlow. It is a mutable version of SharedFlow, which means that it allows emitting values. MutableSharedFlow is a SharedFlow with additional functions to emit values (collect from FlowCollector). SharedFlow only allows collecting values. They both implement Flow type.

It can be compared to a broadcast channel, where multiple producers can send messages and multiple consumers can receive them. Like an event bus. 

```kotlin
suspend fun main(: Unit = coroutineScope {
	val mutableSharedFLow = MutabLeSharedFlow<String>O)
	launch {
		mutableSharedFlow.collect {
			println("#1 received $it")
		}
	}
	launch {
		mutableSharedFlow.collect {
			println("#2 received $it")
		}
	}
	
	delay (1000)
	mutableSharedFLow.emit("Message1")
	mutableSharedFLow.emit("Message2")

	coroutineContext.job.cancelChildren O
}
// (1 sec)
// #1 received Messagel
// #2 received Message1
// #1 received Message2
// #2 received Message2
```

New observers wont receive any previous values. This can be changed by setting the replay parameter when creating the flow. This defined how many elements are kept in the cache and are emitted to new observers. the cache is in the `replayCache`field.

# shareIn

A common use case is transforming a flow into a share flow so multiple consumers can consume the elements. This is what `shareIn` is for. 

```kotlin
val messages: SharedFlow<String> = client. observeMessages()
	.shareIn(
		scope = this,
		started = SharingStarted. Eagerly
	)
```

It takes 3 arguments:

- **scope** - the coroutine which will be used to collect values from the original flow and emit them to this shared flow. Once this scope is cancelled, the shared flow completes.

- **started** - a strategy that determines when our coroutine should start collecting values from the original flow and emitting them to the shared flow. Soon, we will analyze the available strategies.

- **replay** (optional, 0 by default) - how many last values should be emitted to new collectors.

Its important to understand operators called before and after `shareIn` behave differently:

```kotlin
val sharedFLow = flow
	// operators called for every update since the service was created
	.shareIn(
		scope = scope,
		started = SharingStarted.EagerLy
	)
	// operators called for every active subscriber
	
fun observer() = sharedFlow
	// operators called for every active subscriber, parametrized in observer
```


## SharingStarted enum

- **SharingStarted.Eagerly** - immediately starts listening for values and sending them to a flow. Such a flow will observe the upstream flow even if there are no subscribers, for as long as the scope remains active. This is useful when you want your class to observe something throughout its lifetime, regardless of whether there are any subscribers or not.
- **SharingStarted.Lazily** - similar to SharingStarted.Eagerly, but starts listening when the first subscriber appears. This postpones starting shared flow until it is needed, which can save resources if there are no subscribers. The only problem is that even if the last subscriber disappears, it never stops listening, so it will keep consuming resources until the scope is cancelled. I find this strategy least useful. It cannot be used like Eagerly in the previous example, because it would not start listening until the first subscriber appears, and it does not use a connection to the minimum, unlike WhileSubscribed.
- **WhileSubscribed()** - The most resource-efficient strategy. It starts listening when the first subscriber appears; it stops when the last subscriber disappears. This way, it keeps the connection open only when needed, so when there is at least one subscriber.

# StateFlow

Implements SharedFlow but has a shared state in value property.

```kotlin
suspend fun main() = coroutineScope {
	val state = MutableStateFlow("A")
	println(state.value) // A
	state. onEach { println("#1: Value is $it") }.launchIn(this)
	// #1: Value is A
	delay (1000)
	state. value = "B" // Value changed to B
	delay (1000)
	state.onEach { println("#2: Value is $it") }.launchIn(this)
	// #2: Value is B
	delay (1000)
	state.value = "C"
	// #1: Value is C
	// #2: Value is C
}
```

It just requires to set the initial value.

important to note that it only emits values that are different from the current value. So consumers wouldnt be notified if the value was set from A to A above.

Also StateFlows are [[buffer and conflate#Conflate| conflated]] which means if consumers are slower than producer, the consumer wont receive all intermediate values. 

## update

this is a special method of the StateFlow which allows to set the value based on the current value. It guarantees that updates are atomic. 

```kotlin
suspend fun main(): Unit = coroutineScope {
	val sf1 = MutableStateFlow(0)
	coroutineScope {
		repeat (10_000) {
			launch {
				sf1. value += 1
			}
		}
	}
	println(sf1.value) // not 10_000, can be 4244
	
	val sf2 = MutableStateFlow(0)
	coroutineScope {
		repeat (10_000) 1
			launch {
				sf2.update { it + 1}
			}
		}
	}
	println(sf2.value) // 10_000
}
```

# stateIn

is used to turn a Flow into a StateFlow. 

```kotlin
val stateFlow: StateFlow<String> = flow.stateIn(
	scope = this,
	started = SharingStarted. Lazily.
	initialValue = "Empty"
)
```

