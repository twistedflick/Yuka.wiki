```c++
public:
  virtual void Traits::Debuggable::dump(void) const;
```

## Description

The `dump()` method is provided for convenience:

```c++
/* The following two statements are equivalent */
obj->dump();
std::clog << obj << "\n";
```

## See also

* [`Debuggable` trait](Traits%3a%3aDebuggable)
