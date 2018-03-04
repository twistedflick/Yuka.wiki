The base class for all objects (lights, props, etc.) which can appear within a [scene](Scene).

| Class information | &nbsp; |
|---|---|
| Include (C++) | `Yuka/Yuka.hh` |
| Derived from | [`Object`](Object) |
| [Reference-counted?](Reference-counting) | Yes |
| [Traits](Traits) | [`Debuggable`](Traits%3a%3aDebuggable), [`Identifiable`](Traits%3a%3aIdentifiable), [`Scriptable`](Traits%3a%3aScriptable), [`Flexible`](Traits%3a%3aFlexible), [`Observable`](Traits%3a%3aObservable) |
| Subclasses |  [`Prop`](Prop), [`Light`](Light), [`Group`](Group) and [`Scene`](Scene) |

## Creating instances of SceneObject

You cannot create instances of SceneObject directly.

Instead, call [`Yuka::SceneObject::sceneObjectWithKind()`](SceneObject%3a%3asceneObjectWithKind), specifying the kind of object you need to create (e.g., `Sphere`, `Actor`, etc.) and a set of [properties](SceneObject%3a%aProperties) to apply to it.

## Example

### C++

```c++
Yuka::SceneObject *obj;
Yuka::SceneObject::Properties props;

props["@id"] = "ball";
obj = Yuka::SceneObject::sceneObjectWithKind("Sphere", props);
```

## Public class methods

| Method | Description |
|---|---|
| [`sceneObjectWithKind`](SceneObject%3a%3asceneObjectWithKind) | Create a new scene object |

## Public instance methods

| Method | Description |
|---|---|
| [`add`](SceneObject%3a%3aadd) | Add an object to the scene as a child of this one |
| [`remove`](SceneObject%3a%3aremove) | Remove an existing child from the scene |
| [`apply`](SceneObject%3a%3aapply) | Apply a set of properties to an object |
| [`parent`](SceneObject%3a%3aparent) | Obtain a pointer to this object's immediate parent (container) |
| [`scene`](SceneObject%3a%3ascene) | Obtain a pointer to the scene this object is currently part of |

## Events

| Event | Description |
|---|---|
| [`Scene::ObjectAddedToScene`](Events%3a%3aSceneObjectAddedToScene) | Fires when this or a child object is added to a scene |
| [`Scene::ObjectRemovedFromScene`](Events%3a%3aSceneObjectRemovedFromScene) | Fires when this or a child object is removed from the scene |
| [`Scene::ObjectUpdate`](Events%3a%3aSceneObjectUpdate) | Fires when [behaviours](Behaviours) should update this object's [state](Traits#State) | 
| [`Scene::ObjectReparented`](Events%3a%3aSceneObjectReparented) | Fires when this object is added as a child of another object |
| [`Scene::ObjectOrphaned`](Events%3a%3aSceneObjectOrphaned) | Fires when this object is removed from its parent object |

## See also

* [`Scene`](Scene), [_Behaviours_](Behaviours), [_Traits_](Traits)

