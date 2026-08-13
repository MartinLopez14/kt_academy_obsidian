
# Buffer

Sometimes values are emitted faster than they can be processed. By default, the producer gets suspended until the consumer processes the value. This is what we call backpressure. The most basic way to change this behavior is by using a buffer. The buffer initiates a new coroutine for its upstream flow, allowing both the upstream and downstream flows to be processed concurrently.

![[buffer_2_coroutines.png]]

And it also creates a channel between those 2 coroutines. You can set the capacity of that channel and its behaviour on overflow:

```kotlin
buffer(
	buffercapacity: Int = BUFFERED, 
	onBufferOverfLow: BufferOverfLow = BufferOverfLow.SUSPEND
): Flow<T> (
```

When the buffer is full the producer gets suspended until there is space on the buffer.

An example:

```kotlin
suspend fun main() {
	(1.8).asFlow())
	.onEach { println("Producing $it") }
	.buffer(3)
	.collect {
		delay (1000)
		println("Consuming $it")
	}
}

// Producing 1
// Producing 2
// Producing 3
// Producing 4
// Producing 5
// (1 sec)
// Consuming 1
// Producing 6
// (1 sec)
// Consuming 2
// Producing 7
// (1 sec)
// Consuming 3
// Producing 8
// (1 sec)
// Consuming 4
// (1 sec)
// Consuming 5
// (1 sec)
// Consuming 6
// (1 sec)
// Consuming 7
// (1 sec)
// Consuming 8
```

You may be asking why do we print 1 to 5 if the buffer is free? If you go abck to the intr paragraph of this file you see that it explains that a channel is created between the upstream and downstream coroutines. So In this case we send element "1" which goes through the first coroutine (prints) then goes on the channel, then immediately gets consumed by the downstream(delay+consume) coroutine. Then elements 2, 3 and 4 go through first coroutine and then get put on channel. They cant yet get consumed as the downstream coroutine is busy. Then element 5 goes through the upstream coroutine (prints) but then cant be put on the channel as it is full. So it suspends there until the element 1 delay is finished then element 5 can be put on the channel and element 6 can go through the upstream coroutine and be suspended to wait for element 2 downstream coroutine to finish to free up a space on the buffer.

# Conflate

Buffer can be configured to drop elements when it reaches its capacity. The most popular option is to allow only one element in the buffer and drop the oldest one when a new one is emitted. We can achieve this by using buffer(1, BufferOverflow.DROP_OLDEST), or buffer(Capacity.CONFLATED), or by just using conflate() operator.

Its useful when we are only interested in latest state, for example if you get many state changes for the same elements but are only interested in updating once.