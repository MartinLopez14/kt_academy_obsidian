

# TestCoroutineScheduler

When we call `delay` the coroutine is suspended and returned after a set time. We can alter this behaviour using the TestCoroutineScheduler which makes delay operate in virtual time. This virtual time is manually advanced by us.

```kotlin
fun main () {
	val scheduler = TestCoroutineScheduler()
	println(scheduler.currentTime) // O
	scheduler.advanceTimeBy(1_000)
	println(scheduler.currentTime) // 1000
	scheduler.advanceTimeBy(1_000)
	println(scheduler.currentTime) // 2000
}


// 0
// 1000
// 2000
// Some work 1
// 3000
// Coroutine done
```

TestCoroutineScheduler is a class that enables you to schedule tasks to be executed when virtual time advances. To use it on coroutines, we should use a dispatcher that supports it. The standard option is [[Virtual time#StandardTestDispatcher|StandardTestDispatcher]]. When we use it, whenever a coroutine is delayed, its continuation is scheduled to resume by the TestCoroutineScheduler at a specific point in virtual time. So it isn’t waiting in real time; it waits until the scheduler’s time is advanced. The most typical way to do this is by using advanceUntilIdle, which advances virtual time and invokes all the operations from those coroutines.

It is essential to note that StandardTestDispatcher does not advance time on its own. We need to do this ourselves; otherwise, our coroutine will never be resumed.


# StandardTestDispatcher

```kotlin
fun main() {
	val dispatcher = StandardTestDispatcher()
	CoroutineScope(dispatcher).launch {
		println("Some work 1")
		delay (1000)
		println(dispatcher.scheduler.currentTime)
	}
	
	dispatcher.scheduler.advanceUntilIdle()
	println("Done)
}

// 0
// Some work 1
// 1000
// Done
```

StandardTestDispatcher has its own TestScheduler

# UnconfinedTestDispatcher

Works on virtual time like StandardTestDispatcher but immediately invokes any operations until the first delay. Not really useful, better to just use default StandardTestDispatcher and advanceUntilIdle()
# TestScope

Has its own StandardTestDispatcher (and hence TestScheduler) which has shortcut methods to delegate to these two: 

```kotlin
fun main () {
	val scope = TestScope()
	scope.launch {
		delay (1000)
		println("First done")
		delay (1000)
		println("Coroutine done")
	}
	
	println("[${scope.currentTime}] Before") // [0] Before
	scope.advanceTimeBy(1000)
	scope.runCurrent() // First done
	println("[${scope.currentTime}] Middle") // [1000] Middle
	scope.advanceUntilldle() // Coroutine done
	println("[${scope.currentTime}] After") // [2000] After
}
```

`scope.advanceTimeBy` for example delegates to the scheduler, as well as `launch` is launched with the dispatcher.

TestScope can also be created at the class level and then can be reused in setup functions and tests 

```kotlin
class TestCase {

	private val testScope = TestScope()
	
	private lateinit var userService: UserService
	
	
	fun setUp() {
	
		val userService = UserService(testScope)
	
	}
	
	fun testSomething() = testScope.runTest {
		userService.doWork()
	}

}
```


# runTest

runTest starts a coroutine with TestScope and immediately advances it until idle. 

The runTest function creates a scope; like all such functions, it awaits the completion of its children. This means that if you start a process that never ends, your test will never stop. If you need to run something that outlives the test you should run it in the [[Virtual time#BackgroundScope|Background Scope]] 

![[runTest_Architecture.png]]
Effectively, runTest behaves like runBlocking, but it operates on virtual time. The tests will pass immediately (in a couple of milliseconds), and the currentTime will be precisely as expected.

```kotlin
@Test
fun test2() = runTest {
	assertEquals(0, currentTime)
	coroutineScope {
		launch { delay (1000) }
		launch { delay (1500) }
		launch { delay (2000) }
	}
	assertEquals (2000, currentTime)
}
```

# BackgroundScope

every test scope has a background scope. This scope also runs on virtual time but runTest wont treat it as a child and await its termination. Hence you can run coroutines that outlive the test and the test will stop complete. 

```kotlin
@Test
fun 'should increment counter' () = runTest {
	var i = 0
	backgroundScope. launch {
		while (true) {
		delay (1000)
		i+
	}
} // this test will finish because the infinite loop is running in the background scope
```
