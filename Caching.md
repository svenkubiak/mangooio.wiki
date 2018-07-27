mangoo I/O comes with pre-configures Caches based on [Ehcache](http://www.ehcache.org/). To use the default cache in your application, simply inject the cache class.

```java
@Inject
private Cache cache;
```

The cache offers some convenient functions for adding and removing values from the cache.

To use the cache, simply add or remove an entry by a specific key.

```java
String foo = cache.get("myvalue");
```

The default mangoo I/O cache has no expiration of entries. So you need to handle expiration yourself.

#### Creating a custom cache

mangoo I/O comes with way of creating custom cache according to your needs. See the following example on how to register a custom cache.

```java

CacheConfiguration<String, Object> configuration = CacheConfigurationBuilder
    .newCacheConfigurationBuilder(String.class, Object.class, ResourcePoolsBuilder.heap(20000))
    .withExpiry(Expirations.timeToLiveExpiration(Duration.of(10, TimeUnit.MINUTES)))
    .build();

Cache cache = Application.getInstance(CacheProvider.class).registerCacheConfiguration(CACHE_NAME, configuration);
```

Probably a good place to do such a initialization is the [Lifecycle](https://docs.mangoo.io/lifecycle.html) Class.