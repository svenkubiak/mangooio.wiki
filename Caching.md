mangoo I/O ships with pre-configures Caches based on [Ehcache](http://www.ehcache.org/). To use the default cache in your application, simply inject the cache class.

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

mangoo I/O enables your to create custom caches according to your requirement. See the following example on how to register a custom cache.

```java

CacheConfiguration<String, Object> configuration = CacheConfigurationBuilder
    .newCacheConfigurationBuilder(String.class, Object.class, ResourcePoolsBuilder.heap(20000))
    .withExpiry(Expirations.timeToLiveExpiration(Duration.of(10, TimeUnit.MINUTES)))
    .build();

Cache cache = Application.getInstance(CacheProvider.class).registerCacheConfiguration(CACHE_NAME, configuration);
```

This examples creates a cache with 20.000 entries and an expiration timeoout of 10 minutes.

Probably a good place to do such a cache initialization is the [Bootstrap](https://github.com/svenkubiak/mangooio/wiki/Bootstrap) Class.