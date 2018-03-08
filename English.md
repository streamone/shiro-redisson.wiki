If you don't know anything about Redisson. We suggest you taking some minutes to know how to use it. Generally, you don't need to completely master it. Just pay attention to [configuration](https://github.com/redisson/redisson/wiki/2.-Configuration), that is sufficient for using shiro-redisson.

Redisson home page: [https://github.com/redisson/redisson](https://github.com/redisson/redisson)

You can configure shiro-redisson either in java code or in spring xml.

# 1. Shiro Cache
## features
* support cache config according to Spring Cache specification
* support several serialization solutions: JDK Serialization, JSON, Smile, MsgPack, FST and so on
* support common redis servers mode,  including single server, master-salve replication, sentinel, cluster

## programmatic configuration
```java
// Create a RedissonClient object as a redis client
Config redissonCfg = new Config();
redissonCfg.useSingleServer().setAddress("redis://127.0.0.1:6379");
RedissonClient redisson = Redisson.create(redissonCfg);

RedissonShiroCacheManager cacheManager = new RedissonShiroCacheManager();
cacheManager.setRedisson(redisson);
// Optional, the default codec is JsonJacksonCodec
cacheManager.setCodec(new JsonJacksonCodec());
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

    <bean name="codec" class="org.redisson.codec.JsonJacksonCodec"></bean>

    <bean name="cacheManager" class="com.github.streamone.shiro.cache.RedissonShiroCacheManager">
        <property name="redisson" ref="redisson" />
        <!-- Optional, the default codec is JsonJacksonCodec -->
        <property name="codec" ref="codec" />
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

## Shiro ini
Shiro ini is not recommended, because it's insufficiently flexible, such as factory method is not supported. Still, you can use ini to manage authentication and authorization as you like. For example:
```java
DefaultSecurityManager securityManager = new DefaultSecurityManager();
SecurityUtils.setSecurityManager(securityManager);

IniRealm iniRealm = new IniRealm("classpath:shiro.ini");
iniRealm.setCachingEnabled(true);
iniRealm.setAuthenticationCachingEnabled(true);
iniRealm.setAuthorizationCachingEnabled(true);
securityManager.setRealm(iniRealm);

Config redissonCfg = new Config();
redissonCfg.useSingleServer().setAddress("redis://127.0.0.1:6379");
RedissonClient redisson = Redisson.create(redissonCfg);
RedissonShiroCacheManager cacheManager = new RedissonShiroCacheManager();
cacheManager.setRedisson(redisson);
cacheManager.setConfigLocation("classpath:cache-config.json");
cacheManager.init();
securityManager.setCacheManager(cacheManager);
...
```

## NOTE
In shiro, `org.apache.shiro.util.SimpleByteSource` is not serializable. 

When using JDK Serialization, if you use `SimpleByteSource` instance to create SimpleAuthenticationInfo by this constructor `org.apache.shiro.authc.SimpleAuthenticationInfo.SimpleAuthenticationInfo(Object principal, Object hashedCredentials, ByteSource credentialsSalt, String realmName)`,  then serializing will be failed
with ` java.io.NotSerializableException`.

shiro-redisson provide `com.github.streamone.shiro.util.SerializableByteSource` to resolve the problem. 

Just do it like this: 

```java
new SimpleAuthenticationInfo(user.getAccount(),
    user.getPassword(),
    new SerializableByteSource(ByteSource.Util.bytes(Base64.decode(user.getSalt()))),
    this.getName());
```

# 2. Shiro Session
## features
* serialize attributes of session individually as minimum unit
* package redis commands in lua script for high performance (reduce round-trip time)  and supporting transaction
* support several serialization solutions: JDK Serialization, JSON, Smile, MsgPack, FST and so on
* support common redis servers mode,  including single server, master-salve replication, sentinel, cluster

## programmatic configuration
```java
// Create a RedissonClient object as a redis client
Config redissonCfg = new Config();
redissonCfg.useSingleServer().setAddress("redis://127.0.0.1:6379");
RedissonClient redisson = Redisson.create(redissonCfg);

RedissonSessionDao sessionDao = new RedissonSessionDao();
sessionDao.setRedisson(redisson);
// Optional, the default codec is JsonJacksonCodec
sessionDao.setCodec(new JsonJacksonCodec());
RedissonWebSessionManager sessionManager = new RedissonWebSessionManager();
sessionManager.setSessionDAO(sessionDao);
sessionManager.setSessionIdCookie(sessionIdCookie);
sessionManager.setGlobalSessionTimeout(1800000);
...
```

## spring xml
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

    <bean name="codec" class="org.redisson.codec.SnappyCodec"></bean>

    <bean id="sessionDao" class="com.github.streamone.shiro.session.RedissonSessionDao">
        <property name="redisson" ref="redisson" />
        <!-- Optional, the default codec is JsonJacksonCodec -->
        <property name="codec" ref="codec" />
    </bean>

    <bean id="sessionManager" class="com.github.streamone.shiro.session.RedissonWebSessionManager">
        <property name="sessionDAO" ref="sessionDao" />
        <property name="sessionIdCookie" ref="sessionIdCookie" />
        <property name="globalSessionTimeout" value="1800000" />
    </bean>
    ...
</beans>
```

## shiro-redisson VS Shiro built-in implementation
Shiro provides built-in session dao: `org.apache.shiro.session.mgt.eis.EnterpriseCacheSessionDAO`, it implements session persistence depends on Shiro Cache. Generally, EnterpriseCacheSessionDAO is used with `org.apache.shiro.cache.ehcache.EhCacheManager` to manage sessions in EhCache, taking the advantage of it's high performance and disk persistence.

It's a good solution for standalone environment, but cluster and distributed environment is not supported. The Official suggestion is using EhCache with Terracotta. shiro-redisson is an alternative solution based on redis.

Other differences:
* shiro-redisson provides `com.github.streamone.shiro.session.RedissonSessionDao`, it's designed to be independent of Shiro Cache, because the Cache API isn't suitable for Session on two aspects: performance and consistency.
> EnterpriseCacheSessionDAO will serialize and save the entire session instance into cache, even you just update only one attribute in it. It's low efficiency and will generate dirty data under high concurrency. RedissonSessionDao serializes attribute of session as minimum unit.

* `org.apache.shiro.session.mgt.SimpleSession` is the default session implementation in Shiro. It customize JDK Serialization by using readObject/writeObject methods, that isn't friendly to other serialization solutions. shiro-redisson provides a new implementation: `com.github.streamone.shiro.session.RedissonSession`, supports not only JDK Serialization but also many other serialization solutions, such as JSON, Avro, Smile, MsgPack, FST and so on. For details, please see [https://github.com/redisson/redisson/wiki/2.-Configuration#codec](https://github.com/redisson/redisson/wiki/2.-Configuration#codec)

* Shiro built-in session managers use scheduled task to clean expired sessions. shiro-redisson use the "Expire" command in redis to reach the same effect. This command sets a timeout on redis key. After the timeout has expired, the key will automatically be deleted.

# 3.About Data Serialization
shiro-redisson takes advantage of redisson for data serialization. So, most of codecs provided by redisson are supported, except for `AvroJacksonCodec`. Avro strongly relies on schemas, thus AvroJacksonCodec must be bound up with specific schema and lose universality. 

For details about codec: [https://github.com/redisson/redisson/wiki/4.-Data-serialization](https://github.com/redisson/redisson/wiki/4.-Data-serialization)


