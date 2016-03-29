Object pooling is an optimization pattern. It's used to improve performance by re-using objects instead of allocating memory for them. The primary concern in C# is not memory fragmentation but avoiding to have the garbage collector re-claim unused memory when ever it wants during game play. Nothing is worse than having lag for the player during a battle scene or intensive game play action.

To use a pooled object:

 1. Request a free pooled object; `Pool.Create()`. This calls `IPoolable.Initialize(delegate)`, passing the internal `Pool.Return` method to the `IPoolable` through the delegate.
 2. Release it; `IPoolable.Return()`. It's up the IPoolable to call the return delegate, if available. It should return false if the delegate has already been used.

```
        private class TestPoolable : IPoolable
        {
            private ReturnToPoolDelegate _returnAction;
...
            void IPoolable.Initialize(ReturnToPoolDelegate returnAction)
            {
                _returnAction = returnAction;
            }
            
            public bool Return()
            {
                // check if this instance has already been returned
                if (_returnAction == null)
                {
                    // failed to return to pool; already returned
                    return false;
                }
                // not yet returned, return it now
                _returnAction.Invoke(this);
                // set the delegate to null, so we don't accidentally return it again
                _returnAction = null;
                return true;
            }
...
        }
```

Note that there is currently no checking if you are accidentally returning an object more than once per instance. (For future version of object pool, I suppose an array of flags with same array index could be stored for objects in use, though this does make things more complex for the `Pool`.)

If all the objects in the pool are in use, there is an option to kill an existing pooled object by passing `killIfEmpty = true` for `Pool.Create`. Requesting an available pooled object has `O(1)` time complexity. Returning a pooled object has `O(n)` time complexity where `n` is the number of objects in use in the `Pool`. However, if returning the "oldest" or "youngest" requested object from the pool, returning has `O(1)` time complexity. Thus, for a `O(1)` use of `Pool`, say a particle system for example, use the killing option and just don't return objects to the pool yourself.

(The code could be changed so returning is always `O(1)` if we didn't have to account for keeping a double ended queue of used objects for killing an object by force for which the returned object could be at any index in the circular array. This is effectively similar to `List<T>.Remove(item)` on the "in use" queue however, removing an object from the front or end of the queue is `O(1)`. I think it's acceptable to have `O(n)` time complexity for returning as long as requesting a free pooled object is always `O(1)`.)

Internally, free pooled objects are stored in a circular array as a double ended queue. Request for a pooled object dequeues from the front of the "free" queue. Returning a pooled object enqueues to the back of the "free" queue. Objects in use are also stored in a circular array as a double ended queue which is used to find an object in use to forcibly kill when the `Pool` is empty and `Pool.Create(killIfEmpty = true)` is called. The oldest object is in the `Pool` is killed, by dequeueing from the front of the "in use" queue. Calling `Pool.Create()` enqueues to the back of the "in use" queue. Thus requesting an object by forcibly killing an existing object is effectively dequeueing from the front of the "in-use" and enqueuing to the back of the "in use" queue.