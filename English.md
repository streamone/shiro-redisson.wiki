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
cacheManager.setConfigLocation("classpath:cache-config.json");
cacheManager.init();

DefaultSecurityManager securityManager = new DefaultSecurityManager();
SecurityUtils.setSecurityManager(securityManager);
securityManager.setCacheManager(cacheManager);
```


## spring xml



# Shiro Session

## java code


## spring xml