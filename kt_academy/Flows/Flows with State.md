There are some operators that can keep some state and use it to process the next value.

# scan

`scan` is also sometimes referred to as the runningFold. Its an intermediate operation that emits all the intermediate accumulation values. `scan` emits the initial value first and sets it as its accumulator. Then, for each value received from upstream, it applies the operation to the accumulator and this value, emits the result, and sets it as the new accumulator.

```kotlin
suspend fun main () {
	flowof(1, 2, 3, 4)
	.onEach { delay (1000) }
	.scan(0) { acc, v → acc + v }
	.collect { println(it) }
}
// 0
// (1 sec)
// 1
// (1 sec)
// 3
// (1 sec)
// 6
// 1 sec)
// 10
```

The typical use case for scan is when we have a flow of updates or changes, and we need an object that is the result of these changes.

```kotlin
val messagesListFlow: Flow<List<Message> = messagesFlow
	.scan(messages) { acc, message → acc + message }
```

# drop

A way to ignore some amount of elements on a flow

```kotlin
suspend fun main () {
	('A'.. 'Z'). asFlow()
	.drop (20) // [U, V, W, X, Y, Z]
	.collect { print(it) } // UVWXYZ
}
```

# take

only consume the first X amount of elements

```kotlin
suspend fun main () {
	('A'.. 'Z'). asFlow()
	.take (5) // [A, B, C, D, E]
	.collect { print(it) } // ABCDE
}
```

# distinctUntilChanged

```kotlin
suspend fun main() {
	flowof (1, 2, 2, 3, 2, 1, 1, 3)
	.distinctUntilChanged ()
	.collect { print(it) } // 123213
}
```

Ignores elements that were identical to the previous element.

