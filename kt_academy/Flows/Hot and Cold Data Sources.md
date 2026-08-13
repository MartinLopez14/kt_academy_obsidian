Channels were meant to be the most basic way to communicate between coroutines but due to their "hot" behaviour devs had trouble using them so Flows were introduced to Kotlin to enable data processing in a declarative manner.

First we need to explain the differences between Hot and Cold sources.

# Hot Data Sources

Hot data sources are conceptually rooted in object-oriented programming. Those are objects that hold elements. Elements can often be added or removed. Consequently, they are eager, produce elements independently of their consumption, and store these elements. Collections like List, Set, or Map are hot data sources. Additionally, the Channel is a hot data source; even though the sender and receiver can suspend each other, these are still two independent processes.


# Cold Data Sources

Cold data sources are conceptually rooted in functional programming. They are definitions of operations that can be executed on demand (conceptually closer to lambda expressions than to collections). In consequence, they are lazy, perform their operations on demand, and store nothing. Sequence and Java Stream are cold data sources. Additionally, Flow and RxJava streams (Observable, Single, etc.) are considered cold data sources, although they may exhibit some hot behavior or hot variants, which will be discussed later.

# Hot vs Cold

```kotlin
fun main() {
	val l = buildlist {
		repeat (3) {
			println("L: Adding User$it")
			add ("User $it")
		}
	}
	val 12 = l.map {
		println("L: Processing $it")
		"L Processed Sit"
	}
	
	
	val s = sequence {
		repeat (3) {
			println("S: Adding User$it")
			yield("User$it")
		}
	}
	
	val s2 = s.map {
		println("S: Processing $it")
		"S Processed $it"
	}
	
	println(l2.first()
	println(l2.first()
	
	println(s2.first()
	println(s2.first()

}
// L: Adding User0
// L: Adding User1
// L: Adding User2
// L: Processing User®
// L: Processing User1
// L: Processing User2
// L Processed User0
// L Processed User0

// S: Adding Usero
// S: Processing User0
// S Processed User0
// S: Adding User0
// S: Processing User0
// S Processed User0
```

You can see above Lists which are HOT immediately process when they created. 

Streams which are COLD process lazily so arent processed until they are "consumed" .

Flows behave like streams and would produce the same output as above, but flows are based on suspending functions which support structured concurrency, cancellation and backpressure.

