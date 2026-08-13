
# Async Coroutine Builders

`launch` and `async` are asynchronous coroutine builders

they are built as extensions on CoroutineScope. CoroutineScope serves as a parent and a config of coroutines. 


## Launch

launch is asynchronous. Here is how it behaves.

```kotlin
import kotlinx. coroutines. GlobalScope
import kotlinx.coroutines.delay
import kotlinx.coroutines. Launch

fun main {
	GlobalScope.launch { delayAndPrintHello(1) }
	GlobalScope.launch { delayAndPrintHello(2) }
	GlobalScope.launch { delayAndPrintHello(3) }
	println("Hello")
	Thread.sleep(2000L)
}
suspend fun delayAndPrintHello(index: Int) {
	delay(1000L)
	println("World!" + index)
}
// Hello
// (1 sec)
// World!1
// World!2
// World!3
```
If we did it without the launches this is how it would work.

```kotlin
import kotlinx.coroutines. delay
import kotlinx. coroutines. launch

suspend fun main() {
	delayAndPrintHello(
	delayAndPrintHello(
	delayAndPrintHello(
	println("Hello")
suspend fun delayAndPrintHello() {
	delay (1000L)
	println("World!")
}
// (1 sec)
// World!
// (1 sec)
// World!
// (1 sec)
// World!
// Hello
```

the launch method returns a `Job` which allows us to join it to wiat for it to finish. It also allows us to cancel and check the state of the job too. 

`join` suspends until the coroutine is finished. 

```kotlin
import kotlinx.coroutines.GlobalScope
import kotlinx.coroutines.delay
import kotlinx.coroutines. Launch

suspend fun main() {
	val job1 = GlobalScope.launch { delayAndPrintHello() }
	val job2 = GlobalScope.Launch { delayAndPrintHello() }
	val job3 = GlobalScope.launch { delayAndPrintHello() }
	println("Hello")
	job1.join()
	job2.join()
	job3.join()
	// or joinAll(job1, job2, job)
	// or listof(job1, job2, job3).joinAll()
}
```



## async

similar to launch but returns a `Deferred<T>` which implements Job and includes a `await` function to wait for the coroutines result. 

await, like launch, suspends so we can guarantee order, see the following:

```kotlin
import kotlinx.coroutines.GlobalScope
import kotlinx.coroutines.async
import kotlinx.coroutines.delay

suspend fun main() {
	val value1 = GlobalScope.async {
		delay (3000L)
		1
	}
	val value2 = GlobalScope.async {
		delay (2000L)
		2
	}
	val values = GlobalScope.async {
		delay (2000L)
		3
	}
	println("Calculating")
	print (value1. await())
	print (value2. await())
	print (value3. await())
}

//Calculating
// (3 sec)
// 123 (order is guaranteed, as we await for values in order)
```

if in that example value 3 took 4 secs, we would print "1 2" after 3 seconds then wait another 1 second before printing "3".


`awaitAll` can be used to await multiple deferred values. 

```kotlin
suspend fun main() {
	val result = listof(
		GlobalScope.async ( delay (2000L); "A" },
		GlobalScope.async { delay (2000L); "B" },
		GlobalScope.async { delay(2000L); "C" }
	).awaitAll()
	println(result)
}
// (2 sec)
// [A, B, C]
```




In general, launch is mainly used to start coroutines on a scope, and async is used to start asynchronous subprocesses in other coroutines. 

# Blocking Coroutine Builders

## runBlocking

`runBlocking` starts a coroutine but blocks the thread that it was called on. It creates a coroutine (and hence scope) similar to `coroutineScope` builder but `runBlocking` is blocking where `coroutineScope` is suspending. 

`runBlocking` is usually for entering the world of coroutines from synchronous code that isnt coroutine based. For example if we need to support some legacy blocking controllers we could do something like this:

```kotlin
class UserService(
	private val userRepository: UserRepository,
) {
	suspend fun findUserById(id: String): User {
		return userRepository.findUserById
	} 
	
	// Blocking alternative for legacy parts of our application
	fun findUserByIdBlocking(id: String): User = runBlocking {
		findUserById(id)
	}
	// •••
	}
```

It acts as the bridge between blocking and suspending worlds.

It should NOT be used in suspending functions. 

It should also not be used at the main function, as runBlocking forces all child coroutines to run on the same thread it is blocking because it sets the Dispatcher.:

```kotlin
fun main() = runBlocking {
	println(Thread.currentThread() .name)
	launch {
		println(Thread.currentThread() .name)
	}
}
// main
// main


suspend fun main() = coroutineScope {
	println(Thread. currentThread().name)
	launch {
		println(Thread.currentThread().name)
	}
}
// main
// DefaultDispatcher-worker-1
```

