For dependency injections mangoo I/O uses [Google Guice](https://github.com/google/guice) which is enhanced with additional functionality from [Netflix Governator](https://github.com/Netflix/governator).

The simplest use case for dependency injection is to inject a class as a member variable.

```java
@Inject
private MyClass myClass;
```

You can also grap an instance of a class using the static function of the Application class.

```java
MyClass myClass = Application.getInstance(MyClass.class);
```

The most recommended approach is to use injection through the constructor.

```java
private Foo foo;

@Inject
public MyClass(Foo foo) {
    this.foo = Objects.requireNonNull(foo);
}
```

With the us of Netflix Governator you can als enhance injection with usefull features like @PreConstruct, @PostConstruct, etc. See the [Lifecycle Manager page](https://github.com/Netflix/governator/wiki/Lifecycle-Management) of Governator for more information on this.

