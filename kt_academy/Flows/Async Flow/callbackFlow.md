
Similar to a channelFlow, but it allows us to register a callback that will send elements to the flow when an event occurs. 

Here is an example callback API:

```kotlin
api.register(object : Callback {
	override fun onNextValue(value: T) {
	// This method is called when a new value is available
	}
	override fun onApiError(cause: Throwable) {
	// This method is called when an error occurs
	}
	override fun onCompleted() {
	// This method is called when the API is completed
	}
})
```

This api can be wrapped in a callbackFlow like so:

```kotlin
fun fLowFrom(api: CallbackBasedApi): Flow<T> = callbackFlow {
	val callback = object : Callback {
		override fun onNextValue(value: T) {
			trySendBlocking(value)
		}
		override fun onApiError(cause: Throwable) {
			cancel(CancellationException("API Error", cause))
		}
		override fun onCompleted() = channel.close()
	}
	api.register(callback)
	awaitClose { api. unregister(callback) }
}
```

Here are some useful methods of wrapping callbacks with callbackFlow:

**awaitClose** { ... } - a function that suspends until the channel is closed. Once it is closed, it invokes its argument. awaitClose is very important for callbackFlow. Take a look at the example below. Without awaitClose, the coroutine will end immediately after registering a callback. This is natural for a coroutine: its body has ended, and it has no children to wait for, so it ends. We use awaitClose (even with an empty body) to prevent this, and we listen for elements until the channel is closed in some other way.

**trySendBlocking**(value) - similar to send, but it is blocking instead of suspending, so it can be used on non-suspending functions.

**close**() - ends this channel.

**cancel**(throwable) - ends this channel and sends an exception to the flow.