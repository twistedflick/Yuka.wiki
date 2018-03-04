The base class for all objects (lights, props, etc.) which can appear within a [scene](Scene).

| Class information | &nbsp; |
|---|---|
| Derived from | [`Object`](Object) |
| [Traits](Traits) | [`Debuggable`](Traits%3a%3aDebuggable), [`Identifiable`](Traits%3a%3aIdentifiable), [`Scriptable`](Traits%3a%3aScriptable), [`Flexible`](Traits%3a%3aFlexible), [`Observable`](Traits%3a%3aObservable) |
| Subclasses |  [`Prop`](Prop), [`Light`](Light), [`Group`](Group) and [`Scene`](Scene) |

## Public class methods

* `static SceneObject * `[`sceneObjectWithKind`](SceneObject%3a%3asceneObjectWithKind)`(const std::string kind, Properties properties);`

## Public instance methods

* `virtual void `[`add`](SceneObject%3a%3aadd)`(SceneObject *child);`
* `virtual void `[`remove`](SceneObject%3a%3aremove)`(SceneObject *child);`
* `virtual void `[`apply`](SceneObject%3a%3aapply)`(Properties properties);`
* `virtual SceneObject *`[`parent`](SceneObject%3a%3aparent)`(void);`
* `virtual Scene *`[`scene`](SceneObject%3a%3ascene)`(void);`

## Events

* [`Scene::ObjectAddedToScene`](Events%3a%3aSceneObjectAddedToScene)
* [`Scene::ObjectRemovedFromScene`](Events%3a%3aSceneObjectRemovedFromScene)
* [`Scene::ObjectUpdate`](Events%3a%3aSceneObjectUpdate)
* [`Scene::ObjectReparented`](Events%3a%3aSceneObjectReparented)
* [`Scene::ObjectOrphaned`](Events%3a%3aSceneObjectOrphaned)


## See also

* [`Scene`](Scene)

