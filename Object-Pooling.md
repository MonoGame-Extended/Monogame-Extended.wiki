Object pooling is an optimization pattern. It's used to improve performance, in certain cases, by re-using objects instead of allocating memory for them on demand. In C/C++, one the things object pooling has to offer is a solution to avoid [memory fragmentation](http://stackoverflow.com/questions/3770457/what-is-memory-fragmentation). In C#, we don't have to worry about memory fragmentation thanks to [garbage collection](https://msdn.microsoft.com/en-us/library/ee787088(v=vs.110).aspx). However, garbage collection can be still be too expensive for certain parts of real-time applications, especially on mobile devices with slower CPUs and simpler garbage collectors. [More details on object pooling here](http://gameprogrammingpatterns.com/object-pool.html).

#### Using Pooled Objects

* Create your pool. This is where all the references to the object instances will be held.
```
var capacity = 50;
var pool = new Pool<MyPoolable>(capacity, index => new MyPoolable());
```
The first parameter is the capacity of the pool; the maximum number of object instances the pool has reference to. Having too large of a capacity will waste memory, but having too small of a capacity will limit the number of object instances that can be pooled. The second parameter is the delegate responsible for creating each object instance. 

* Request a free pooled object.
```
var myPoolable = Pool.Request();
```
This calls `IPoolable.Initialize(delegate)`, passing the internal `Pool.Return` method to the `IPoolable` through the delegate.

* Return the object when it's no longer needed. 
```
myPoolable.Return();
```

#### Implementing the `IPoolable` Interface
Here is an example of an `IPoolable` object.

```
private class TestPoolable: IPoolable 
{
    private ReturnToPoolDelegate _returnAction;

    ...

    void IPoolable.Initialize(ReturnToPoolDelegate returnAction) 
    {
        // copy the instance reference of the return function so we can call it later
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