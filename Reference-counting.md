Many classes (all of those ultimately derived from [`Object`](Object)) employ _manual reference-counting_ as a means of managing the lifecycle of an instance.

All reference-counted objects have a private reference count: a positive integer which reflects how many users of the object (such as instances of other classes) hold references to it.

This broadly mirrors the manual reference counting approach implemented in [Objective-C](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/MemoryMgmt/Articles/MemoryMgmt.html) and [COM](https://msdn.microsoft.com/en-us/library/windows/desktop/ms692481(v=vs.85).aspx).

## Object lifecycle in a nutshell

1. A newly-created instance has a reference count of `1`
2. Whenever you need keep a pointer to an object which extends beyond the current call scope (for example, setting a member variable, or handing an object to a different thread), you must increase the reference count by calling [`retain()`](Object%3a%3aretain).
3. When you no longer require a reference to an object, you must relinquish it by calling [`release()`](Object%3a%3arelease).
4. When the reference count reaches zero (that is, there are no longer any outstanding references to it), the object is immediately destroyed and any destructors are invoked.

## Weak references

Sometimes, it can be necessary for two objects to hold pointers to each other: for example, when implementing a parent/child relationship.

If both pointers are reference-counted as described above, the result is a circular dependency, preventing either object from ever being destroyed.

To avoid this situation arising, _one_ of the pointers should be designated *weak*: that is, it's just an ordinary pointer to an object, and the `retain()` and `release()` methods are not called when the pointer is stored or reset. You must exercise careful judgement as to which object should maintain the weak reference to the other.

For example, in a parent/child relationship, the parent will typically hold a _strong_ reference to the child, while the child will hold a _weak_ reference to the parent: if it was the other way around, releasing the last remaining reference to a child could cause an entire chain of objects (from the child upwards) to be unexpectedly released, which is almost certainly undesirable. In contrast, the strong-child/weak-parent pattern means that, for example, [scene objects](SceneObject) can be added to a [scene](Scene), and will continue to exist as part of the scene until either they are explicitly removed, or until the scene itself is destroyed.

## See also

* [`Object`](Object)
