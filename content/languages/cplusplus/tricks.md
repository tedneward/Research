title=C++ Tricks
tags=language, native, c++
summary=Tricks for C++ developers I've found.
~~~~~~

#### `required` pseudo-keyword

```
struct {
  template <typename T>
  operator T() const { static_assert(sizeof(T) < 0); }
} inline constexpr required;
```

This little snippet defines `required` as an object that claims to be convertible to anything, but will fail to compile if you actually do that.

```
struct Config {
  std::string hostname = required;
  std::uint16_t port = required;
};
```

With this type, if I construct an aggregate and initialize all of the fields, the implicit conversion from `required` doesn't occur. No problems at all. Everything compiles. If I forget a field though, the implicit conversion triggers and fails. I can't forget to initialize a field. This is better than providing defaults for the fields, since it's not at all clear what the correct default host or port should be. localhost:8080 is safe, but probably not what you wanted.

