
# Unlimited

channel with capacity Channel.UNLIMITED that has an unlimited capacity buffer, and send never suspends.

# Buffered

 channel with concrete capacity size or Channel.BUFFERED (which is 64 by default and can be overridden by setting the kotlinx.coroutines.channels.defaultBuffer system property in JVM).

This type also allows you to control what happens when the buffer is full:

## BufferOverflow

- SUSPEND (default) - when the buffer is full, suspend on the send method.
- DROP_OLDEST - when the buffer is full, drop the oldest element.
- DROP_LATEST - when the buffer is full, drop the latest element.
unfortunately the produce function doesnt allow to set a custom onBufferOverflow so we need to define a channel using the function Channel

```kotlin
val channel = Channel<Int>(
	capacity = 2,
	onBufferOverfLow = BufferOverfLow.DROP_OLDEST
)
```
# Rendezvous

channel with capacity 0 or Channel.RENDEZVOUS (which is equal to 0), meaning that an exchange can happen only if sender and receiver meet (so it is like a book exchange spot, instead of a bookshelf).

# Conflated

channel with capacity Channel.CONFLATED which has a buffer of size 1, and each new element replaces the previous one.

This is the same as setting channel buffer to 1 and onBufferOverflow to DROP_OLDEST.

TODO maybe give example for each one

