## Core objects

* [`Object`](Object)
  * [`SceneObject`](SceneObject)
    * [`Group`](Group)
    * [`Light`](Light)
      * [`PointLight`](PointLight)
    * [`Prop`](Prop)
      * [`Primitive`](Primitive)
        * [`Sphere`](Sphere)
        * [`Cube`](Cube)
    * [`Scene`](Scene)
  * [`SceneParser`](SceneParser)
    * [`XMLSceneParser`](XMLSceneParser)

## Intrinsics

* [`Mesh`](Mesh)
* [`Face`](Face)
* [`Vector`](Vector)
  * [`Point`](Point)
  * [`Orientation`](Orientation)
  * [`Size`](Size)

## Traits

* [`Trait`](Traits%3a%3aTrait)
  * [`Debuggable`](Traits%3a%3aDebuggable)
  * [`Flexible`](Traits%3a%3aFlexible)
  * [`Identifiable`](Traits%3a%3aIdentifiable)
  * [`Listening`](Traits%3a%3aListening)
  * [`Observable`](Traits%3a%3aObservable)
  * [`Scriptable`](Traits%3a%3aScriptable)
  * [`Solid`](Traits%3a%3aSolid)
  * [`Spatial`](Traits%3a%3aSpatial)

## Behaviours

* [`Behaviour`](Behaviours%3a%3aBehaviour)
  * [`Spy`](Behaviours%3a%3aSpy)
  * [`Transform`](Behaviours%3a%3aTransform)

## Events

* [`Event`](Events%3a%3aEvent)
  * [`Scene`](Events%3a%3aScene)
    * [`ObjectAddedToScene`](Events%3a%3aSceneObjectAddedToScene)
    * [`ObjectRemovedFromScene`](Events%3a%3aSceneObjectRemovedFromScene)
    * [`ObjectUpdate`](Events%3a%3aSceneObjectUpdate)
    * [`ObjectReparented`](Events%3a%3aSceneObjectReparented)
    * [`ObjectOrphaned`](Events%3a%3aSceneObjectOrphaned)
