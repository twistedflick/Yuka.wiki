# Traits::Debuggable

Instances with the `Debuggable` trait can be dumped to a [`std::ostream`](http://en.cppreference.com/w/cpp/header/ostream), such as [`std::clog`](https://en.cppreference.com/w/cpp/io/clog), using `operator<<`.

## Inheritance

`Traits::Debuggable` is derived from [`Trait`](Traits::Trait).

## Public instance methods

* `virtual void `[`dump`](Traits::Debuggable::dump)`(void) const;`

## Public class methods

* `static void `[`debug`](Traits::Debuggable::debug)`(void);`

## Example

```c++

Scene *scene = Yuka::Scene::sceneFromPath(argv[1]);
std::clog << scene << "\n";
```
