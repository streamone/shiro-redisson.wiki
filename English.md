If you don't know anything about Redisson. We suggest you taking some minutes to know how to use it. Generally, you don't need to completely master it. Just pay attention to [configuration](https://github.com/redisson/redisson/wiki/2.-Configuration), that is sufficient for using shiro-redisson.

Redisson home page: [https://github.com/redisson/redisson](https://github.com/redisson/redisson)

You can configure shiro-redisson either in java code or in spring xml.

# Shiro Cache
## java code
```java
// Create a RedissonClient object as a redis client
Config redissonCfg = new Config();
redissonCfg.useSingleServer().setAddress("redis://127.0.0.1:6379");
RedissonClient redisson = Redisson.create(redissonCfg);

RedissonShiroCacheManager cacheManager = new RedissonShiroCacheManager();
cacheManager.setRedisson(redisson);
// Cache config is optional
cacheManager.setConfigLocation("classpath:cache-config.json");
cacheManager.init();
...
```

## spring xml
Reference Document: [https://github.com/redisson/redisson/wiki/14.-Integration-with-frameworks#141-spring-framework](https://github.com/redisson/redisson/wiki/14.-Integration-with-frameworks#141-spring-framework)

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:redisson="http://redisson.org/schema/redisson"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd
       http://redisson.org/schema/redisson
       http://redisson.org/schema/redisson/redisson.xsd
">
    <redisson:client id="redisson">
        <redisson:single-server address="redis://127.0.0.1:6379" />
    </redisson:client>

    <bean name="cacheManager" class="com.github.streamone.shiro.cache.RedissonShiroCacheManager">
        <property name="redisson" ref="redisson" />
        <!-- Cache config is optional -->
        <property name="configLocation" value="classpath:cache-config.json" />
    </bean>

    <bean id="lifecycleBeanPostProcessor" class="org.apache.shiro.spring.LifecycleBeanPostProcessor"/>
    ...
</beans>
```

## cache config
Cache config is optional. 

Redisson provides Redis based Spring Cache implementation made according to Spring Cache specification. `org.redisson.spring.cache.CacheConfig` is a built-in Cache config as a part of it. There is no similar config in Shiro Cache specification. So, we use it here to manage lifecycle of key/value entities in cache instance exactly.

Each Cache instance has three important parameters: ttl, maxIdleTime and maxSize, and stores data infinitely if they are not defined or equal to 0.

Both JSON and YAML config format are supported.
### JSON format
```json
{
  "shiro-authenticationCache": { "ttl": 0, "maxIdleTime": 0, "maxSize": 10000 },
  "shiro-authorizationCache": { "ttl": 0, "maxIdleTime": 0, "maxSize": 10000 }
}
```
### YAML format
```yaml
---
shiro-authenticationCache:
  ttl: 0
  maxIdleTime: 0
  maxSize: 10000
shiro-authorizationCache:
  ttl: 0
  maxIdleTime: 0
  maxSize: 10000
```

# Shiro Session

## java code


## spring xml