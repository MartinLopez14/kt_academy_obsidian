
# debounce

suspends element emission until a specified time, and drops it if a new element is emitted before the time elapses.

```kotlin
suspend fun main () {
	flow {
		emit(1)
		delay (400)
		emit (2)
		delay(600)
		emit (3)
		delay(1000)
		emit (4)
		delay (1000)
		emit (5)
		delay(1000)
		emit (6)
		delay (1000)
		emit(7)
	}
	.debounce (800)
	.collect { println(it) }
}
// 3
// (1 sec)
// 4
// (1 sec)
// 5
// (1 sec)
// 6
// (0.2 sec)
// 7
// (0.4 + 0.6 + 0.8 = 1.8 sec)
```

# sample

```kotlin
suspend fun main() {
	flow {
		repeat (9) { // Only the last element will be received
			delay(100)
			emit(it)
		}
		delay(1000)
		emit(10) // This element will be received
		delay (200)
		emit(11) // This element will be received
		delay (1000)
		emit(12) // This element will be ignored
		// due to flow completion
	}.sample (1000)
	.collect { println(it) }
}
// (1 sec)
// 8
// (1 sec)
// 10
// (1 sec)
// 11
```

`sample` is used to limit the number of events processed in a specific time period. For example, if you have a flow of location updates, you might want to process only one update per second to save battery.