Simplest way to tart a async process in a flow is to use `channelFlow`. Once it gets collected, it creates a channel and a new coroutine. This coroutine starts asynchronously and sends elements to the channel. The collector receives elements from this channel. That is why inside channelFlow, we use send to send elements to the channel. Flow will receive those elements from the channel and emit them to the collector. Example:

```kotlin
suspend fun main() {
	val flow = channelFlow {
		repeat(3) {
		delay(1000)
		send("Hello $it")
	}
	
	flow.collect {
		println(it)
		delay(1000)
	}
}

// (1 sec)
// Hello O
// (1 sec)
// Hello 1
// (1 sec)
// Hello 2
// (1 sec)
```

If we launched the flow as a normal flow, we would have 2 second delays between each element as its synchronous elements and hence synchronous delays. Normal flows are synchronous and hence collect synchronously so the delays above would happen sequentially.

channelFlow creates a coroutine so the producing can happen concurrently with the collecting. The new coroutine is started when collect is called and runs until it completes or is cancelled.

Here is another example of asynchronouse nature of channelFlow:

```kotlin
// channelFlows have default 64 capacity channel

suspend fun main() {
	channelFlow {
		repeat (200) {
			send(it)
			println("Sent $it")
		}
	}
		// .buffer(128) // This is how we could increase the Limit
	.collect {
		delay(1000)
		println("Collected $it")
	}
}
// Sent 0
// Sent 1
// ...
// Sent 63
// Sent 64
// (1 sec)
// Collected 0
// Sent 65
// (1 sec)
// Collected 1
// Sent 66
// •••
```

You can see we can send 64 elements onto the channel  immediately on collect, then on the 65th we have to wait for the 1st element's collect before sending another. If we had used a normal flow, it would be "sent 0", "collect 0", "sent 1"

A real world explanation would be sending out bid requests to dsps which each take different amounts of time and we want to return the response onto the flow immediately when we receive it:

```kotlin
suspend fun bidRequestCoordinator() = coroutineScope {
    val dsps = listOf("dsp1", "dsp2", "dsp3")

	channelFlow {
		withTimeout(1001.milliseconds) {
			dsps.forEach { dsp ->
				launch {
					val bidResponse = sendBidRequest(dsp)
					send(bidResponse)
				}
			}
		}
	}
	.collect {
		println("Collected $it")
	}
        
}

suspend fun sendBidRequest(dsp: String) : String {
	val randomDelay = (500..1000).random().milliseconds
	delay(randomDelay)
	return "BidResponse received after $randomDelay for $dsp"
}

// Collected BidResponse received after 725ms for dsp3
// Collected BidResponse received after 787ms for dsp2
// Collected BidResponse received after 924ms for dsp1
```

