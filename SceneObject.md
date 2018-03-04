The base class for all objects (lights, props, etc.) which can appear within a [scene](Scene).

| Class information | &nbsp; |
|---|---|
| Include (C++) | [`Yuka/Yuka.hh`](https://github.com/twistedflick/Yuka/blob/master/Headers/Yuka/Yuka.hh) |
| Derived from | [`Object`](Object) |
| [Reference-counted?](Reference-counting) | Yes |
| [Traits](Traits) | [`Debuggable`](Traits%3a%3aDebuggable), [`Identifiable`](Traits%3a%3aIdentifiable), [`Scriptable`](Traits%3a%3aScriptable), [`Flexible`](Traits%3a%3aFlexible), and [`Observable`](Traits%3a%3aObservable) |
| Subclasses |  [`Prop`](Prop), [`Light`](Light), [`Group`](Group), and [`Scene`](Scene) |
| Source header | [`Yuka/SceneObject.hh`](https://github.com/twistedflick/Yuka/blob/master/Headers/Yuka/SceneObject.hh) |
| Source | [`SceneObject.cc`](https://github.com/twistedflick/Yuka/blob/master/Sources/SceneObject.cc) |

## When to use SceneObject

You cannot create instances of SceneObject directly.

Instead, call [`Yuka::SceneObject::sceneObjectWithKind()`](SceneObject%3a%3asceneObjectWithKind), specifying the kind of object you need to create (e.g., `Sphere`, `Actor`, etc.) and a set of [properties](SceneObject%3a%aProperties) to apply to it.

## When to subclass SceneObject

Generally, it should not be necessary to subclass `SceneObject`—creating new [behaviours](Behaviours) will usually accomplish the same goals.

However, if you need to implement a new [trait](Traits) in order to support some new kinds of behaviours, then you would need to create scene object classes which have that trait so that the behaviours can function.

## Notable subclasses

There are relatively few direct subclasses of `SceneObject` and they are all fundamental to a typical scene. Most important amongst these is [`Scene`](Scene), itself a subclass of `SceneObject`—that is, a scene is a scene object like any other: it can have properties, attached behaviours, be [observed](Traits%3a%3aObservable), and even be inserted into another scene.

## Example

### C++

```c++
Yuka::SceneObject *obj;
Yuka::SceneObject::Properties props;

/* Define the properties we wish to set on the new object;
 * this one will simply have an identifier within the scene
 * it would be hypothetically added to.
 */
props["@id"] = "ball";
/* Now create a "Sphere" object, supplying it our properties */
obj = Yuka::SceneObject::sceneObjectWithKind("Sphere", props);
if(!obj)
{
   /* Handle error */
}
/* Do something with the newly created object */
myscene->add(obj);
/* Release our reference to the sphere */
obj->release();
```

## Public class methods

| Method | Description |
|---|---|
| [`sceneObjectWithKind`](SceneObject%3a%3asceneObjectWithKind) | Create a new `SceneObject` instance |

## Public instance methods

| Method | Description |
|---|---|
| [`add`](SceneObject%3a%3aadd) | Add a `SceneObject` to the scene as a child of this one |
| [`remove`](SceneObject%3a%3aremove) | Remove one of our existing children from the scene |
| [`apply`](SceneObject%3a%3aapply) | Apply a set of properties to this object |
| [`parent`](SceneObject%3a%3aparent) | Obtain a pointer to this object's immediate parent (containing) `SceneObject` |
| [`scene`](SceneObject%3a%3ascene) | Obtain a pointer to the [`Scene`](Scene) this object is currently part of |

## Events

| Event | Fires when… |
|---|---|
| [`Scene::ObjectAddedToScene`](Events%3a%3aSceneObjectAddedToScene) | this or a child object is added to a scene |
| [`Scene::ObjectRemovedFromScene`](Events%3a%3aSceneObjectRemovedFromScene) | this or a child object is removed from the scene |
| [`Scene::ObjectUpdate`](Events%3a%3aSceneObjectUpdate) | [behaviours](Behaviours) should update this object's [state](Traits#state) | 
| [`Scene::ObjectReparented`](Events%3a%3aSceneObjectReparented) | this object is added as a child of another object |
| [`Scene::ObjectOrphaned`](Events%3a%3aSceneObjectOrphaned) | this object is removed from its parent object |

## See also

* [`Scene`](Scene), [_Behaviours_](Behaviours), [_Traits_](Traits)
