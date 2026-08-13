Is what is returned by async and launch coroutine builders. async returns `Deferred<T>` but that implements the Job interface. 

Every Coroutine has its own Jb accessed in the Coroutine's CoroutineContext. 

Job actually implements CoroutineContext for some reason. This can then break the parent-child relationship from coroutine builders. for example:

```kotlin
suspend fun main() = coroutineScope {
	val j1: Job = coroutineContext.job
	val j2: Job = launch {
		delay (1000)
	}
	val j3: Job = Job()
	val j4: Job = async(j3) {
		delay (1000)
	}
	printTable(j1, j2, j3, j4)
}
```
in the above example the launch coroutine has its parent as the `coroutineScope{}` but the async coroutine doesnt because its parent job is overriden in the builder by j3, which is not built with the parent-child relationship. so theres not structured concurrency for async builder to the other coroutines and is not guaranteed to complete before coroutineScope completes.

Just avoid doing that.


## Synchronising Coroutines using Job or CompletableDeferred

There is one reasonable use of Job() builder: It can be used to synchronize coroutines. One coroutine can wait for its completion using join, and another coroutine can complete it using complete. This way, one coroutine can wait for another coroutine to finish something.

```kotlin
val paymentCompleted = Job()
launch {
	completePayment ()
	paymentCompleted. complete()
	makePaymentNotification()
}
launch {
	val invoice = createInvoice)
	paymentCompleted. join()
	sendInvoice(invoice)
}
```

Handy!

You can also have a Deferred value like this using CompletableDeferred, and then use `complete` and `await` respectively. 


# SupervisorJob

SupervisorJob is a special kind of job that ignores all exceptions in its children. 

```kotlin
fun main(): Unit = runBlocking {
	val scope = CoroutineScope(SupervisorJob))
	scope.launch {
		delay(1000)
		throw Error("Some error")
	}
	scope. launch {
		delay(2000)
		println("Will be printed")
	}
	delay (3000)
	println(scope.isActive)
}
// (1 sec)
// Exception...
// (2 sec)
// Will be printed
// true
```

Above the first coroutine fails but the parent ignores this and thus does NOT cancel itself and thus does not cancel the other coroutine. A normal Job would cancel all these.


NOTE: SupervisorJob only ignores exceptions in its direct children. If a child of a child has an exception, it propagates to the parent of that child (assuming that this parent is a regular Job).

```kotlin
fun main(): Unit = runBlocking €
	val scope = CoroutineScope(SupervisorJob)) // A
	scope.launch { // B
		deLay 2000)
		println("Will be printed") // 1
	}
	scope.launch { // C
		launch {
			delay(2000)
			println("Will not be printed") // 2
		}
		launch {
			delay(1000)
			throw Error("Some error") // 3
		Launch {
			delay(2000)
			println("Will not be printed") // 4
	}

	delay(3000)
	println(scope.isActive)
}
```

Above the coroutine 3 errors and hence cancels its parent job C which causes coroutine 2 and 4 to be cancelled. But then the job A ignores the cancellation on C and so its doenst cancel itself nor cancel coroutine B.


*DO NOT USE SUPERVISORJOB AS A COROUTINE BUILDER ARGUMENT*

`launch(SupervisorJob) {` will not behave as intended. Remember that Job is the only context that is not inherited, so it becomes a parent when it is passed to a coroutinebuilder. So in this case, SupervisorJob has only one child which is the launch that the SupervisorJob was passed to. An example hierarchy would then look like

```
SupervisorJob
	Launch(with its own regular Job)
		Coroutine A
		Coroutine B
```

Therefore, an exception in coroutine A would cancel its parent Job (regular Job) and coroutine B. This would cause confusion in the code and most likely is not intended behaviour.

So `withContext(SupervisorJob())` , `runBlocking(SupervisorJob())`, `async(SupervisorJob())` and `launch(Supervisorjob())` all will not work as expected. 

The only way to start a coroutine with a SupervisorJob is to use supervisorScope


# SupervisorScope

This creates a coroutineScope but instead it uses a [[Job#SupervisorJob|SupervisorJob]] instead of a regular one. 

It is a shortcut for `CoroutineScope(SupervisorJob))` 

SupervisorScope does not support changing Context. If you need to both change context and use a SupervisorJob, you need to wrap supervisorScope with withContext.

```kotlin
suspend fun run() {
	withContext(dispatcher) {
		supervisorScope {
			myActions.forEach {
				launch { runAction(it) }
			}
		}
	}
}
```

Remember that you cant use `withContext(SupervisorJob())` to achieve ignoring child errors, you need to do it like its shown above.

A gotcha in SupervisorScope:

```kotlin
runBlocking {
	supervisorScope {

		val str1 = async<String> {
			delay(1000)
			throw RuntimeException("str 1 failed")
		}
		val str2 = async {
			delay (2000)
			"Text2"
		}

		println(str1.await()) // will throw and cancel everything
		println(str2.await()) // wont get here
	}
}
```

awaiting a deferred will throw the exception if the coroutine its awaiting throws, so an exception at the supervisorscope level will cancel it and all its children. For this case we would need to surround the str1.await with a try-catch.



