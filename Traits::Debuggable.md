Instances with the `Debuggable` trait can be dumped to a [`std::ostream`](http://en.cppreference.com/w/cpp/header/ostream), such as [`std::clog`](https://en.cppreference.com/w/cpp/io/clog), using `operator<<`.

| Class information | &nbsp; |
|---|---|
| Include (C++) | [`Yuka/Yuka.hh`](https://github.com/twistedflick/Yuka/blob/master/Headers/Yuka/Yuka.hh) |
| [Reference-counted?](Reference-counting) | **No**<br>_See note 1 (below)_  |
| Derived from | [`Trait`](Traits%3a%3aTrait)
| Source header | [`Yuka/Traits/Debuggable.hh`](https://github.com/twistedflick/Yuka/blob/master/Headers/Yuka/Traits/Debuggable.hh) |
| Source | [`Traits/Debuggable.cc`](https://github.com/twistedflick/Yuka/blob/master/Sources/Traits/Debuggable.cc) |

### Notes

1. Traits themselves are not reference-counted, but classes exhibiting them often will be. See the reference for the class exhibiting this trait for information on whether instances' lifecycles are managed through reference-counting.

## Public class methods

| Method | Description |
|---|---|
| [`debug`](Trait%3a%3aDebuggable%3a%3adebug) | Enable verbose debugging output when dumping objects |

## Public instance methods

| Method | Description |
|---|---|
| [`dump`](Trait%3a%3aDebuggable%3a%3adump) | Dump this object to `std::clog` |

## Example

### C++

```c++

Scene *scene = Yuka::Scene::sceneFromPath(argv[1]);
std::clog << scene << "\n";
```

## See also

* [`Identifiable` trait](Traits%3a%3aIdentifiable)