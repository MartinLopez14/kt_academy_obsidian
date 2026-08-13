It is not uncommon to have multiple flows that we want to combine into a single one. There are multiple ways to do this, depending on the use case. 

# merge

The simplest way to combine multiple flows is to use a merge. Its result flow contains all elements from all merged flows. Each flow is collected in a separate coroutine, allowing them to be processed concurrently. The resulting flow is complete when all merged flows have completed. All merged flows are cancelled when the resulting flow is cancelled. Merge is a top-level function that can accept any number of flows as parameters.

```kotlin
suspend fun main () {
	val ints: Flow Int> = flow0f(1, 2, 3)
		.onEach { delay(120) }
	val doubles: FLow<Double> = fLow0f(0.1, 0.2, 0.3)
		.onEach { delay(100) }
		
	val together: Flow<Number> = merge(ints, doubles)
	print(together.toListQ) // I0.1, 1, 0.2, 2, 0.3, 3]
}
// (0.36 sec)
```

# zip

Another way to combine flows is by using the zip function. It connects elements from two flows into pairs. We need to specify how to connect those elements using a lambda. The resulting flow completes when either of the merged flows completes. All merged flows are cancelled when the resulting flow is cancelled. zip is an extension function on Flow, allowing it to be called on one flow and another flow passed as a parameter.

```kotlin
suspend fun main ( {
	val flow1 = fLowOf("A", "B", "C")
		.onEach { delay(400) }
	val flow2 = fLow0f(1, 2, 3, 4)
		.onEach { delay (1000) }
	flow1.zip(fLow2) { f1, f2 → "${f1}_${f2}" }
		.collect { println(it) }
}

// (1 sec)
// A_1
// (1 sec)
// B_2
// (1 sec)
// C_3
```

# combine

We can rarely assume that elements from two flows are logically connected. More often, we want to combine the latest elements from multiple flows. For this, we use combine. The key difference is that combine emits a new combination whenever any source provides an update. Every new element replaces its source's latest element. If there is an element from every source, any element change leads to a new combination that gets emitted. The resulting flow completes when all combined flows complete. All combined flows are cancelled when the resulting flow is cancelled. There is a top-level function that combines with vararg sources, and an extension function on Flow that takes another flow as a parameter.


```kotlin
suspend fun main () {
	val flow1 = fLowOf("A", "B", "C")
		.onEach { delay(400) }
	val flow2 = fLowof(1, 2, 3, 4)
		.onEach { delay(1000) }
	fLow1. combine(fLow2) { f1, f2 → "${f1}_${f2}" }
		.collect { println(it) }
}
// (1sec)
// B_1
// (0.2 sec)
// C_1
// (0.8 sec)
// C_2
// (1 sec)
// C_3
// (1 sec)
// C_4
```

combine is typically used when we need to observe two sources of changes actively. If you want to have elements emitted whenever a change occurs, you can add initial values to each combined flow (to have the initial pair).