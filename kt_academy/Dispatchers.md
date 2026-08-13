
Default is Dispatchers.Default but runBlocking runs on Main.

A dispatcher orchestrates how coroutines are suspended and continued and where. It by defaults uses the amount of cores the CPU has. You can limit this by setting the limitParallelism.

```kotlin
private val dispatcher = Dispatchers.Default.limitedParallelism(5)
```



## IO Dispatcher

The simplest dispatcher that can be used for blocking operations is Dispatchers.IO. It works just like Dispatchers.Default, but it has a larger limit of threads.

Dispatchers.IO is only needed if you have an API that blocks threads. If you use suspending functions, you can use any dispatcher. You do not need to use Dispatchers.IO if you want to use a network or database library that provides suspending functions. In many projects, this means you might not need to use Dispatchers.IO at all.

The limitedParallelism behaviour is different for IO Dispatcher. When we use limitedParallelism on Dispatchers.IO, we create a new dispatcher that has an independent limit of threads, which is not related to the Dispatchers.IO limit. This means that the new dispatcher can run independently of the Dispatchers.IO limit, and it will not block other services that use Dispatchers.IO.

The limits you set for IO Dispatchers are independent of each other, thats why you can time the following two launches at the same time and they dont affect each other.

```kotlin
suspend fun main(): Unit = coroutineScope {
	launch {
		printCoroutinesTime (Dispatchers.I0) // IO deaults to 64 threads
		// Dispatchers.IO took: 2074
	}
	launch {
		val dispatcher = Dispatchers.I0
			.limitedParallelism(100)
		printCoroutinesTime(dispatcher)
		// LimitedDispatcher@XXX took: 1082
	}
}
suspend fun printCoroutinesTime(
	dispatcher: CoroutineDispatcher
) {
	val test = measureTimeMillis {
		coroutineScope {
			repeat (100) {
				launch (dispatcher) {
					Thread.sleep(1000)
				}
			}
		}
	}
	println("$dispatcher took: $test")
}
```


Example:

Imagine a newsletter system that needs to send bulk emails on a daily schedule and also have user registrations. We dont really care how fast the emails take and we do care about the response times of registrations. Each of these services should have its own dispatcher with a limit. This way, they will not block each other. The question is what the size of their limits should be. This is a hard question that has no simple answer. It depends on what we care about more: response time or resource usage. 

If we care more about response time, we should set a higher limit. If we care more about resource usage, we should set a lower limit. In this case, I don't care that the newsletters take a bit longer to send; it would be perfectly fine even if it took an hour, so I could use a small limit, like 5. On the other hand, I care about the registration confirmation emails being sent as soon as possible, and I don't think this service will ever be used too intensively, so I could set a much higher limit, like 50. Even in most extreme cases, I do not want to block too many threads, because it would expose us to attacks (a big number of requests could block enough threads to cause out-of-memory errors).

## Loom Dispatcher

The JVM platform introduced a new technology known as Project Loom. Project Loom uses coroutines under the thread API. In practice, if you use a virtual thread executor, blocking operations are not a problem because they release the underlying carrier thread, so nothing is really blocked. That means blocking threads on newVirtualThreadPerTaskExecutor is a lot like suspending coroutines. This means using Project Loom practically eliminates our problem with threads draining resources. This is how a loom dispatcher can be created (that requires JVM 21+ and possibly --enable-preview flag)

```kotlin
val loomDispatcher = Executors
	.newVirtualThreadPerTaskExecutor()
	.asCoroutineDispatcher)
	
val Dispatchers.Loom: CoroutineDispatcher
	get() = loomDispatcher
```

Loom Dispatchers should be cosntantly preferred over Dispatchers.IO for blocking operations. And even can be used instead of Dispatchers.Default. We can just set the Loom Dispatcher as the default one and not have to use any other dispatcher. 

## runInterruptible

When a coroutine is suspended, a thread will not get interrupted, which is why blocking operations cannot be canceled before they complete. This mechanism is considered suitable for most dispatchers, as thread interruption would require starting a new thread in our pool. 

However, when using the Loom dispatcher, we should not be afraid to start new threads, so thread interruption is not a problem. This is why, when we use Loom dispatcher, and we make a blocking interruptible call, the best way to do it is to use runInterruptible, which interrupts the thread when the coroutine is canceled.

```kotlin
suspend fun sendEmail(email: Email) {
	val request = Request().apply {
		method = Method. POST
		endpoint = "mail/send"
		body = email
	}
	runInterruptible(Dispatchers. Loom) {
		sendGrid.api(request) // This is a blocking function
	}
}
```



## BlockHound Library

Blockhound library detects if there are blocking calls in non-blocking dispatchers in your code.

https://github.com/reactor/BlockHound



