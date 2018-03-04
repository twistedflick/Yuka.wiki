The base class for [reference-counted](Reference-counting) objects.

| Class information | &nbsp; |
|---|---|
| Include (C++) | [`Yuka/Yuka.hh`](https://github.com/twistedflick/Yuka/blob/master/Headers/Yuka/Yuka.hh) |
| [Reference-counted?](Reference-counting) | Yes |
| [Traits](Traits) | [`Debuggable`](Traits%3a%3aDebuggable), [`Identifiable`](Traits%3a%3aIdentifiable), and [`Scriptable`](Traits%3a%3aScriptable) |
| Subclasses |  [`SceneObject`](SceneObject), [`Behaviour`](Behaviours%3a%3aBehaviour), and [`SceneParser`](SceneParser) |
| Source header | [`Yuka/Object.hh`](https://github.com/twistedflick/Yuka/blob/master/Headers/Yuka/Object.hh) |
| Source | [`Object.cc`](https://github.com/twistedflick/Yuka/blob/master/Sources/Object.cc) |

## When to use `Object`

You cannot create instances of `Object` directly, and as such instances have no particular behaviour of their own, doing so would not be useful.

## When to subclass `Object`

You should subclass `Object` when you want to create a new kind of [reference-counted](Reference-counting) class providing capabilities an existing class does not offer.

## Notable subclasses

There are relatively few direct subclasses of `Object`, but most notable amongst these is [`SceneObject`](SceneObject), the base class for the different kinds of objects which can appear in a [scene](Scene).

## Public instance methods

| Method | Description |
|---|---|
| [`retain`](Object%3a%3aretain) | Retain a reference to this object |
| [`release`](Object%3a%3arelease) | Release a retained reference to this object |

## See also

* [`SceneObject`](SceneObject), [_Traits_](Traits), [_Reference-counting_](Reference-counting)

