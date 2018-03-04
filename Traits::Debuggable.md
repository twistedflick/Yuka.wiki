Instances with the `Debuggable` trait can be dumped to a [`std::ostream`](http://en.cppreference.com/w/cpp/header/ostream), such as [`std::clog`](https://en.cppreference.com/w/cpp/io/clog), using `operator<<`.

## Inheritance

`Traits::Debuggable` is derived from [`Trait`](Traits%3a%3aTrait).

## Public instance methods

* `virtual void` [`dump`](Traits%3a%3aDebuggable%3a%3adump) `(void) const;`

## Public class methods

* `static void `[`debug`](Trait%3a%3aDebuggable%3a%3adebug)`(void);`

## Example

```c++

Scene *scene = Yuka::Scene::sceneFromPath(argv[1]);
std::clog << scene << "\n";
```