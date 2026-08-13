Exception Handling has two rules when it comes to structured concurrency:

- Synchronous coroutines (like `coroutineScope`, `withContext`, or `runBlocking`) are expected to return a result, so in case of an exception, they throw it. This is the same behavior as for regular functions.

- Asynchronous coroutine builders (`async` and `launch`) propagate exceptions that end their body to their parents via the scope. An exception received this way is treated as if it occurred in the parent coroutine.


```kotlin
suspend fun fetchUserDetails): UserDetails = coroutineScope {
	val userData = async { fetchUserData()) }
	val userPreferences = async { fetchUserPreferences() }
	UserDetails(userData.await(), userPreferences.await())
}
```

If there were a exception thrown by `fetchUserPreferences` it will end the async coroutine builder body with that exception and would propagate to the parent which is the `coroutineScope`which would cancel all its children (so would cancel the `fetchUserData` async) and would propagate the original exception to whatever it calling `fetchUserDetails`.

## Exception Propagation

This behaves exactly like normal non-coroutine work does. A exception in a child will be propagated to its parent and then its parent and then its parent etc. 

If a coroutine ends with an exception it will cancel all its children. 

```kotlin
fun main): Unit = runBlocking {
	Launch {
		launch {
			delay (1000)
			throw Error("Some error")
		}
		launch {
			delay (2000)
			println("Will not be printed")
		}
		launch {
			delay(500) // faster than the exception
			println("Will be printed")
		}
	}
	launch {
		delay (2000)
		println("Will not be printed")
	}
}
// Will be printed
// Exception in thread "main" java. Lang.Error: Some error...****
```

## Catching Exceptions

Usual Exception Handling may use try catch to handle Exceptions. But in coroutine world this may not be what you want. For example:

```kotlin
suspend fun fetchUserDetails): UserDetails = coroutineScope {
	val userData = async { fetchUserData()) } // will finish regardless  if fetchUserPrefences throws Exception
	val userPreferences = async {
		try {
			fetchUserPreferences()
		} catch (e: Exception) { // this catch swallows the structured concurrency cancellation feature
			print("Some Error")
			null
		}
	}
	UserDetails(userData.await(), userPreferences.await())
}
```

In this case if `fetchUserPreferences` throws an Exception then it is"ignored" and we just return null for that coroutine. That may be what we want but if we want the whole function to cancel and all the child coroutines too then we need to refactor this slightly:

```kotlin
suspend fun fetchUserDetails): UserDetails = try {
	coroutineScope {
		val userData = async { fetchUserData()) } // cancelled when fetchUserPreferences throws
		val userPreferences = async { fetchUserPreferences() }
		
		UserDetails(userData.await(), userPreferences.await())
	}
catch (e: Exception) {
	print("Some Error")
	null
}
```

In this implementation we return null for the entire UserDetails and we also propagate the exception from `fetchUserPreferences` to the `coroutineScope` parent and hence we cancel the `fetchUserData` coroutine too because a parent cancellation cancels all children. 


If you want to achieve what the first implementation is trying to do in a more idiomic way then you would use a [[Job#SupervisorJob|SupervisorJob]] which ignores exceptions of its children.


