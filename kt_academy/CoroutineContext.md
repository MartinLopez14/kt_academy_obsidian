
Coroutine builders have CoroutineContext as a first param. 

Kotlin Coroutines utilise CoroutineContext as a configuration, state, and relation builder for coroutines. It is implemented as a Composite pattern for easy creation and merging.

CoroutineContext is pretty much a set/map of CoroutineContext.Element instances. and every Element is also a CoroutineContext. This means we can add two Elements together (or two contexts) and will get a resulting Context containing both elements. 

Because its implemented as a Composite pattern it makes it possible to add either a single element or a collection of CoroutineContext to wherever it is expected. 

```kotlin
launch (CoroutineName ("Name1")) { ... }
launch (CoroutineName ("Name2") + Job()) { ... }
```

### Coroutine Context Hierarchy

An important characteristic of CoroutineContext is that **it gets propagated from parent to child coroutines**. All context elements (except Job) will be used by all Coroutines in the hierarchy. It is also passed to every suspend function so its always available in them. 

A simplified formula to calculate a coroutine context is:

```
defaultContext + parentContext + childContext
```

And new elements replace old ones with the same key, so the child context will take precedence for elements with keys in parent or default. 

There is one special context called Job, which keeps the state of the current coroutine. It is the only context that is not inherited because each coroutine must have its own job.

### withContext

If you want to modify a context for a suspend function, you can use withContext, which behaves like coroutineScope but changes the context for the coroutine it creates. It is a suspending function, so it can be used in other suspending functions. the only difference with coroutineScope {} is that it changes the CoroutineContext. so withContext(EmptyCoroutineContext) is the same as coroutineScope {}. 

### CurrentCoroutineContext

sometimes we want to know what context we are in, the CoroutineScope object has a property `coroutineContext`. Although there is a trick there because`coroutineContext` is ambiguous because it exists in two places:                                                                                                                                                                                  
  - As a property on CoroutineScope (receiver)                                                                                                                                                                                                    
  - As a top-level suspend property in kotlin.coroutines                                                                                                                                                                                          
  Kotlin resolves receiver properties first. So inside any block with a CoroutineScope receiver (launch, coroutineScope, runTest, etc.), coroutineContext refers to the scope's context, not the currently executing coroutine's context. These   
  can differ:
```kotlin
suspend fun doWork() {                                                   
      // No receiver here — both would work the same                     
      coroutineContext           // ✅ fine here                          
      currentCoroutineContext()  // ✅ also fine                          
      
      coroutineScope {                                                   
          // Now `this` is a CoroutineScope
          coroutineContext           // ❌ refers to the scope's context
          currentCoroutineContext()  // ✅ always the real current context
      }                                                                  
  }
```

  `currentCoroutineContext()` is a suspend function, not a property, so it can't be shadowed. It always returns the real context of the coroutine that's running right now.                                                                         
  Rule: use `currentCoroutineContext()` in suspend functions.   
