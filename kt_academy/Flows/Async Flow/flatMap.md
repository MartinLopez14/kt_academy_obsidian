A key category of flow operators that can initiate new coroutines is flat maps. In general, flatMap is a function that we call on type X, that transforms its elements into X, and flattens the result to achieve X. For collections, it just maps elements into collections and flattens them.

Similarly, flatMap for a flow should transform each element of the flow into a flow and produce a flow as a result. there are 3 flatMap methods.

# flatMapConcat

The sequential option. Once an element produces a flow, this flow is collected and only after this is finished is another element requested to create another flow. 

```kotlin
fun flowFrom(elem: String) = flowOf (1, 2, 3)
	.onEach { delay(1000) }
	.map {"${elem}_${it}" }
}
suspend fun main() {
	flowOf ("A", "B", "C")
	.flatMapConcat {flowFrom(it) }
	.collect { println(it) }
}
// (1 sec)
// A_1
// (1 sec)
// A_2
// (1 sec)
// A_3
// (1 sec)
// B_1
// (1 sec)
// B_2
// (1 sec)
// B_3
// (1 sec)
// C_1
// (1 sec)
// C_2
// (1 sec)
// C_3
```

# flatMapMerge

This intoruces asynchrony. Each flow is started on a new coroutine and is processed concurrently. This example is similar to the one above but uses `flatMapMerge` . The overall processing time is 3 seconds now instead of 9.

```kotlin
fun flowFrom(elem: String) = flowOf (1, 2, 3)
	.onEach { delay(1000) }
	.map {"${elem}_${it}" }
}
suspend fun main() {
	flowOf ("A", "B", "C")
	.flatMapMerge { flowFrom(it) }
	.collect { println(it) }
}
// (order may vary)
// (1 sec)
// A_1
// B_1
// C_1
// (1 sec)
// A_2
// B_2
// C_2
// (1 sec)
// A_3
// B_3
// C_3
```

We can also set the number of flows that can be processed concurrently using the concurrency parameter in flatMapMerge. 

```kotlin
fun flowFrom(elem: String) = flowOf (1, 2, 3)
	.onEach { delay(1000) }
	.map {"${elem}_${it}" }
}
suspend fun main() {
	flowOf ("A", "B", "C")
	.flatMapMerge { flowFrom(it) }
	.collect { println(it) }
}
// (order may vary)
// (1 sec)
// A_1
// B_1
// (1 sec)
// A_2
// B_2
// (1 sec)
// A_3
// B_3
// (1 sec)
// C_1
// (1 sec)
// C_2
// (1 sec)
// C_3
```

The typical use for flatMapMerge is if we need to request data for each element in a flow. You could just do this using a .map { async {requestData } } call on a collection but there are a couple advantages of using flow.

- We can control the concurrency parameter and decide how many categories we want to fetch at the same time (to avoid sending hundreds of requests at the same time)
- We can return the Flow and send the following elements as they arrive (so, on the function use-side, they can be handled immediately).

```kotlin
suspend fun getOffers(
	categories: List<Category>
): List<Offer> = coroutineScope {
	categories
		.map { async { api.requestOffers(it) } }
		.flatMap { it. await() }
}

// A better solution
suspend fun getoffers (
	categories: List<Category>
) : Flow<Offer> = categories.asFlow()
	.flatMapMerge (concurrency = 20) {
		flow { emit(api.requestOffers(it)) }
	}
}
// or suspend {api. requestOffers(it) }. asFlow()
```

Note:
flatMapMerge introduces asynchrony only for the collection of the flows, not for their creation. Hence why we needed to wrap api.requestOffers(it) with flow builder above. You cannot use flowOf instead, because then suspension would happen during the creation of the flow, not during its collection. 



# flatMapLatest

The last function is flatMapLatest. It forgets about the previous flow once a new one appears. With every new value, the previous flow processing is forgotten. So, if there is no delay between "A", "B", and "C", then you will only see "1_C", "2_C", and "3_C".

But it gets more interesting when the elements in the initial flow are delayed:

```kotlin
fun flowFrom(elem: String) = flowOf(1, 2, 3)
	.onEach { delay(1000) }
	.map {"${elem}_$fit}" }
}
suspend fun main ( {
	flowOf ("A", "B", "C")
		.onEach { delay(1200) }
		.flatMapLatest { flowFrom(it) }
		.collect { println(it) }
}
// (2.2 sec)
// A_1
// (1.2 sec)
// B_1
// (1.2 sec)
// C_1
// (1 sec)
// C_2
// (1 sec)
// C_3
```

is that (after 1.2 sec) "A" starts its flow, which was created using flowFrom. This flow produces an element "1_A" in 1 second, but 200 ms later, "B" appears, and this previous flow is closed and forgotten. "B" flow managed to produce "1_B" when "C" appeared and started producing its flow. This one will finally produce elements "1_C", "2_C", and "3_C", with a 1-second delay in between.

