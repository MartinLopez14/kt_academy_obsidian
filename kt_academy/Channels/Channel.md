
A channel is a non-blocking primitive for communication between coroutines that allows us to send multiple values.

![[channel_image.png]]

Where each value is sent and received by ***exactly one coroutine.**

Channel is an interface that implements two other interfaces:

- `SendChannel`, which is used to send elements (adding elements) and to close the channel;

- `ReceiveChannel`, which receives (or takes) the elements and can also close this channel.

```kotlin
interface SendChannel<in E> {
	suspend fun send(element: E)
	fun close (): Boolean
	// ...
}
interface ReceiveChannel<out E>
	suspend fun receive: E
	fun cancel(cause: CancellationException? = null)
	// ...
}

interface Channel<E> : SendChannel<E>, ReceiveChannel<E>
```

Notice both `send` and `receive` are suspend functions, this is important.

- When we try to `receive` and there are no elements in the channel, the coroutine is suspended until the element is available. 
- `send` will be suspended when the channel reaches its capacity.

A channel might have any number of senders and receivers. However, the most common situation is when there is one coroutine on both sides of the channel. Here is a simple example

```kotlin
suspend fun main(): Unit = coroutineScope {
	val channel = Channel<Int>O
	launch {
		repeat (5) { index →
			delay(1000)
			println("Producing next one")
			channel.send(index * 2)
		}
	}
	
	launch {
		repeat (5) {
			val received = channel.receive())
			println(received)
		}
	}
}
// (1 sec)
// Producing next one
// 0
// (1 sec)
// Producing next one
// 2
// (1 sec)
// Producing next one
// 4
// (1 sec)
// Producing next one
// 6
// (1 sec)
// Producing next one
// 8
```

## Receiving

The above way only works if the receiver knows exactly how many elements it needs to receieve, if the sender only sent 4 in the case above, the code with hang waiting for the last element that never comes.

Its better to listen for as long as the sender is willing to send. To receive elements on the channel until it is closed, we could use a for-loop or consumeEach function.

```kotlin
launch {
	for (element in channel) {
		println(element)
	}
}

// or

channel.consumeEach { element →
	println(element)
}
```

NOTE: 

The difference in the two above is that `consumeEach` additionally cancels the channel when its block ends (normally or exceptionally). This means we should use `consumeEach` only when we’re the only receiver of this channel. Otherwise, we should use for-loop.

## Sending

So far we have been sending onto a channel in a naive way:

```kotlin
launch {
	repeat (5) { index →
		delay(1000)
		println("Producing next one")
		channel.send(index * 2)
	}
}
```

The common problem with this way of sending elements is that it is easy to forget to close the channel, especially in the case of exceptions. If one coroutine stops producing because of an exception, the other will wait for elements forever. It is much more convenient to use the produce function, which is a coroutine builder that returns ReceiveChannel.

```kotlin
val channel - produce {
	repeat (5) { index →
		delay(1000)
		println("Producing next one")
		channel.send(index * 2)
	}
}
```

The `produce` function closes the channel whenever the builder coroutine ends in any way (finished or cancelled). 

# onUndeliveredElement

One more Channel function parameter which we should know about is onUndeliveredElement. It is called when an element couldn't be handled for some reason. Most often this means that a channel was closed or cancelled, but it might also happen when send, receive, receiveOrNull, or hasNext throw an error. We generally use it to close resources that are sent by this channel.

```kotlin
val channel = Channel<Resource>(
	capacity,
	onUndeliveredElement = { resource →
		resource.close()
	}
)
```

# Fan Out

Multiple coroutines can receive from a single channel; however, to receive them properly, we should use a for-loop

```kotlin
fun CoroutineScope.produceNumbers() = produce {
	repeat(10) {
		delay(100)
		send(it)
	}
}

fun CoroutineScope.launchProcessor(
	id: Int,
	channel: ReceiveChannel<Int>
) = launch {
	for (msg in channel) {
		println("#$id received $msg")
	}
}

suspend fun main(): Unit = coroutineScope {
	val channel = produceNumbers)
	repeat(3) { id →
		delay(10)
		launchProcessor(id, channel)
	}
}

// #0 received 0
// #1 received 1
// #2 received 2
// #0 received 3
// #1 received 4
// #2 received 5
// #0 received 6
// ...
```

The elements are distributed fairly. The channel has a FIFO (first-in-first-out) queue of coroutines waiting for an element. This is why in the above example you can see that the elements are received by the next coroutines (0, 1, 2, 0, 1, 2, etc).

# Fan In

Multiple coroutines can send to a single channel.

![[channel_fan_in.png]] 

This will also respect the FIFO 

```kotlin
suspend fun sendString(
	channel: SendChannel<String>,
	text: String,
	time: Long
) {
	while (true) {
		delay (time)
		channel.send(text)
	}
}

fun main() = runBlocking {
	val channel = Channel<String>()
	launch { sendString (channel, "foo", 200L) }
	launch { sendString (channel, "BAR!", 500L) }
	repeat (50) {
		println(channel.receive0))
	}
	coroutineContext.cancelChildren()
}


// (200 ms)
// foo
// (200 ms)
// foo
// (100 ms)
// BAR!
// (100 ms)
// foo
// (200 ms)
```

Sometimes we need to merge multiple channels into one :

```kotlin
fun <T> CoroutineScope.fanIn(
	channels: List<ReceiveChannel<T>>
): ReceiveChannel<T> = produce {
	for (channel in channels) {
		launch {
			for (elem in channel) {
				send (elem)
			}
		}
	}
}
```

