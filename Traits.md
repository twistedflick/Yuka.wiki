_Traits_ are particular kinds of capabilities that a class may have.

| Trait | Instance capabilities |
|---|---|
| [`Debuggable`](Traits%3a%3aDebuggable) | Can be dumped to [an output stream](http://en.cppreference.com/w/cpp/header/ostream) |
| [`Flexible`](Traits%3a%3aFlexible) | Can have [behaviours](Behaviours) attached to them |
| [`Identifiable`](Traits%3a%3aIdentifiable) | Read-only properties which describe at run time what kind of object they are |
| [`Listening`](Traits%3a%3aListening) | Can receive [events](Events) from [observable instances](Traits%3a%3aObservable) |
| [`Observable`](Traits%3a%3aObservable) | Can emit [events](Events) which will be delivered to any [listening](Traits%3a%3aListening) instances |
| [`Scriptable`](Traits%3a%3aScriptable) | Named properties can be set at run-time |
| [`Solid`](Traits%3a%3aSolid) | May have [meshes](Mesh) |
| [`Spatial`](Traits%3a%3aSpatial) | Has co-ordinates |

## Traits versus Behaviours

Traits help to define what a class _is_. Traits are specified at compile-time as part of a class definition.

In contrast, [_behaviours_](Behaviours), are things that an instance of a class _has_. Behaviours are added and removed from instances at run-time. Instances of any class which has the [`Flexible`](Traits%3a%3aFlexible) trait may have behaviours attached to it.

Behaviours often interact with traits: for example, the [`Transform`](Behaviours%3a%3aTransform) behaviour modifies the [`Spatial`](Traits%3a%3aSpatial) state of an instance.

## State

Traits are implemented as base classes, and so have their own sets of methods and data members. Amongst these is a trait's _state_, which reflect the properties of an instance which can be managed by behaviours.

For example, a [`Prop`](Prop) exhibits the [`Spatial`](Traits%3a%3aSpatial) trait, which has the following initial state:

```
.spatial = {
	.position = Point(0, 0, 0);
	.rotation = Orientation(0, 0, 0);
	.scale = Size(1, 1, 1);
};
```

A [`Transform`](Behaviours%3a%3aTransform) is the typical way to alter the spatial state, but other behaviours may also modify it.