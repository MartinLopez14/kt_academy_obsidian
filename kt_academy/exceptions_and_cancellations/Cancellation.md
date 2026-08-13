The basic idea behind cancellation is simple: calling cancel from a Job object changes its state to "Cancelling". Here are the consequences of this change:

- All the children of this job also get canceled.
- The job cannot be used as a parent for any new coroutines.
- If this coroutine is suspended, it resumes immediately with a CancellationException.
- Every suspension results with CancellationException being thrown.
- Once the coroutine body is completed and all its children are completed too, it changes its state to "Cancelled".

If we catch it, It is good practice to rethrow this exception to make any outer scopes aware of this cancellation.

## withContext(NonCancellable)

When we cancel a coroutine, its state changes to Cancelling. This means we can launch any child coroutines on it. So for example if we need to do some cleaning up of resources?

```kotlin
suspend fun main(): Unit = coroutineScope {
	val job = launch {
	try {
		println("Coroutine started")
		delay (200)
		println("Coroutine finished")
	} finally {
		println("Finally")
		launch { // This will be ignored because parent is "Cancelling"
			println("Children executed")
		}
		delay(1000L) //will throw CancellationException (suspension point)
		println("Cleanup done")
	}
	
	delay (100)
	job. cancelAndJoin()
	println("Done")
}

// Coroutine started
// (0.1 sec)
// Finally
// Done
```

For these cases where we need to run a coroutine even on parent cancellation we can use `withContext(NonCancellable` :

```kotlin
suspend fun main(): Unit = coroutineScope {
	val job = launch {
	try {
		println("Coroutine started")
		delay (200)
		println("Coroutine finished")
	} finally {
		println("Finally")
		withContext(NonCancellable) {
			launch { 
				println("Children executed")
			}
			delay(1000L)
			println("Cleanup done")
		}
	}
	
	delay (100)
	job. cancelAndJoin()
	println("Done")
}

// Coroutine started
// (0.1 sec)
// Finally
// Done
```

## Long Running Suspend Functions

Because cancellation happens at suspension points, it won’t happen until a suspension. This could be an issue in long CPU tasks or blocking calls. There are two options when dealing with something like this.

### ensureActive

this method can be called on a CoroutineScope, Context or Job. It throws a CancellationException if the state of the Job is not active. 

### yield

this method can be called in any suspending function, not requiring scope. It suspends and resumes which causes redispatching - which means if theres a queue for the dispatcher then the coroutine will wait in the queue. This is considered positive when our operations are demanding threads, as it prevents other coroutines from being starved. yield should be used in suspending functions that make multiple CPU-intensive or blocking operations.

## CoroutineScope Cancellation

If a scope is used as a parent for multiple child coroutines, we can cancel all of them at once by cancelling the parent job. 

However, you must remember that once a job is canceled, it cannot be used as a parent for new coroutines. So, a scope with a canceled job is not useful anymore. This can even be dangerous because trying to start a new coroutine in such a scope will silently do nothing.

```kotlin
suspend fun main) {
	val scope = CoroutineScope(Job())
	scope. cancel
	val job = scope. launch { // will be ignored
		println("Will not be printed")
	}
	delay (1000)
}
```

It is recommended to use the CoroutineContext's cancelChildren() method. This allows us to cancel all the children coroutines at once and allows us to keep the parent job active. 

## CancellationException

CancellationException is thrown when a coroutine is cancelled. If we catch this we should always re-throw it. You can either add a branch of catch specifically for CancellationException but this has some unwanted edge cases. If some other non-coroutine logic throws a CancellationException then we may be re-throwing an exception we don't want to re-throw. 

This is because On JVM, CancellationException is a type alias to java.util.concurrent.CancellationException, which is used in Java's concurrency libraries.

So the safer way is ensureActive which throws CancellationException if cancelled:

```kotlin
suspend fun operation() {
	try {
		// suspending operation
	} catch (e: Exception) {
		// handle all exceptions
		coroutineContext. ensureActive)
	}
}
suspend fun operation() {
	try {
		// suspending operation
	catch (e: Exception) {
		coroutineContext. ensureActive
		// handle non-cancellation exceptions
	}
}
```

**CancellationException is not propagated to the parent**

They only cause cancellation of the current coroutine. 

```kotlin
suspend fun main(): Unit = coroutineScope {
	launch { // 1
		launch { // 2
			delay (2000)
			println("Will not be printed")
		}
		delay (1000)
		throw CancellationException() // 3
	}
	launch { // 4
		delay (2000)
		println("Will be printed")
	}
}
// (2 sec)
// Will be printed
```

In the above example the cancellation 3 cancels the launch 1 and hence cancels its child launch 2, but then it does not propagate to the parent coroutineScope builder and hence doesn't cancel launch 4.

This can be a gotcha cause sometimes developers extend CancellationException which means their exception wont be propagated like normal exceptions and we see unintended behaviour:

```kotlin
// Poor practice, do not do this
class UserNotFoundException : CancellationException)

suspend fun main () {
	try {
		updateUserData ()
	}
	catch (e: UserNotFoundException) {
		println( "User not found")
	}
}
suspend fun updateUserData() = coroutineScope {
	launch { updateUser() } // 1
	launch { updateTweets) } // 2
}
suspend fun updateTweets) {
	delay (1000)
	println("Updating... ")
}

suspend fun updateUser { throw UserNotFoundException() }

// (1 sec)
// Updating...
```

In the above example the developer is intending to catch the `UserNotFoundException`thrown by `updateUser` and print User Not Found but because the `UserNotFoundException` extends CancellationException  that means it will only cancel its current coroutine and not propagate. So it cancels launch 1 but will not propagate to the parent coroutineScope and hence doesn't cancel `updateTweets` or propagate to the try catch in main function.

If we instead extended RuntimeException we would see desired behaviour.

## withTimeout

For operations with a timeout we can use withTimeout which behaves like `coroutineScope` until the timeout is exceeded. It then cancels its children and throws TimeoutCancellationException(a subtype of CancellationException)

**Remember TimeoutCancellationException will not propagate its parent. 

```kotlin
suspend fun main(): Unit = coroutineScope {
	launch { // 1
		launch {// 2, cancelled by its parent
			delay (2000)
			println("Will not be printed")
		}
		withTimeout(1000) { // we cancel launch
			delay (1500)
		}
	}
	launch { // 3
		delay (2000)
		println( "Done")
	}
}
// (2 sec)
// Done
```

In the above example - withTimeout will time out, hence cancel the sibling coroutine launch 2 but will not affect outside of launch 1 and hence not affect launch 3.

There also exists a similar method `withTimeoutOrNull` which doesnt throw an exception.