# Testing StructuredConcurrency

If we need to test a piece of code is respecting structured concurrency we can capture the coroutinecontext and check thats its been passed down from the expected parent: eg we can use the CoroutineName:

```kotlin
@Test
fun `should support context propagation` () = runTest {
	var ctx: CoroutineContext? = null
	val name1 = CoroutineName("Name 1")
	withContext(name1) {
		listOf("A"). mapAsync {
			ctx = currentCoroutineContext()
			it
		}
	}
	assertEquals (name1, ctx?. get(CoroutineName))
}
```

# Testing Cancellation

The easiest way to test cancellation is by capturing the inner function job and verifying its cancellation after the cancellation of the outer coroutine.

```kotlin
@Test
fun `should support cancellation`() = runTest {
	var job: Job? = null
	val parentJob = launch {
		listOf("A"). mapAsync {
			job = currentCoroutineContext().job
			delay(Long. MAX_VALUE)
		}
	}
	delay (1000)
	parentJob. cancel()
	assertEquals(true, job?.isCancelled)
}
```

