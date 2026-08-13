
coroutines live in a hierarchy, coroutines have child and parent coroutines. 

The reason for this is to more easily and powerfully cancel jobs which in turn leads to better resource management.

## Rules of Parent-Child relationship. 

The parent-child relationship has a couple of important consequences:

1. Children inherit context from their parents (but they can also overwrite it, CoroutineContext )

2. A parent cannot complete until all its children have completed.

3. When the parent is canceled, its child coroutines are canceled too (Cancellation)

4. When a child completes with an exception, this exception is passed to the parent (Exception Handling)

## [[Coroutine Builders| Async Coroutine Builders]] Relationships - CoroutineScope

`launch` and `async`are extension functions of CoroutineScope. and their lambda expressions have a receiver of type CoroutineScope.

The purpose of CoroutineScope is to build a relationship between coroutines. Each async coroutine is started on a scope and hence becomes a child of that scope. Each coroutine provides its own scope.

# [[CoroutineScope]] functions

to create a scope inside a suspending function, we use coroutine scope functions:

`coroutineScope`, `withContext` or [[Job#SupervisorScope|supervisorScope]]

these create a new scope, which is a child of the coroutine that called it. It is a synchronous method and suspends the coroutine its called in until completion. 


It important to understand that a suspend function is still outside of coroutine world, and you need to use these coroutinescope builders to create a scope to be able to use asynchronous code. 

Usually `coroutineScope` and `async` are often used together. coroutineScope to create a scope for the async to be called in:

```kotlin
class BestStudentUseCase(
    private val repo: StudentsRepository
) {
    suspend fun getBest(semester: String): Student = coroutineScope {
        val studentIds = repo.getStudentIds(semester)
        if (studentIds.isEmpty()) throw IllegalStateException("")

        val students = studentIds.map { id ->
            async { repo.getStudent(id) }
        }.awaitAll()

        students.maxBy { student -> student.result }
    }
}

data class Student(val id: Int, val result: Double, val semester: String)

interface StudentsRepository {
    suspend fun getStudentIds(semester: String): List<Int>
    suspend fun getStudent(id: Int): Student
}
```


Remember something like 

```kotlin
suspend fun updateUser() = coroutineScope {
// ...
// Don't
launch { sendEvent(UserSynchronized) }
// should be (to call synchronously)
// sendEvent (UserSynchronized)
// or (to call asynchronously), if we have scope property
// scope.launch { sendEvent(UserSynchronized) }
}
```
doesnt make sense. as coroutinescoep suspends the calling method and so launch is effectively synchronous too. If you were doing something after launch that you wanted to do concurrently then it makes sense.