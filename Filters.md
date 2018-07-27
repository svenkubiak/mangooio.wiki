Filters are a way of executing code before each controller or each method is executed. To execute a filter before a controller or method, you can use the @FilterWith annotation.

```java
@FilterWith(MyFilter.class)
```

There are two types of filters in mangoo I/O: Controller or Method filters and a global filter.

