# Redis e Caches

> [[01 - Hibernate ORM com Panache]] | [[00 - Persistencia MOC]]

## 📖 Redis Client

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-redis-client</artifactId>
</dependency>
```

```properties
quarkus.redis.hosts=redis://localhost:6379
quarkus.redis.max-pool-size=6
```

## 🔧 Uso Básico

```java
@ApplicationScoped
public class CacheService {
    
    @Inject
    RedisClient redis;
    
    public void set(String key, String value) {
        redis.set(key, value)
            .subscribe().with(resp -> 
                System.out.println("Set: " + resp));
    }
    
    public Uni<String> get(String key) {
        return redis.get(key)
            .onItem().transform(resp -> 
                resp != null ? resp.toString() : null);
    }
    
    public Uni<Void> delete(String key) {
        return redis.del(key)
            .replaceWithVoid();
    }
    
    // Expiry
    public Uni<Void> setWithExpiry(String key, String value, long seconds) {
        return redis.setex(key, seconds, value)
            .replaceWithVoid();
    }
}
```

## 📋 Cache Annotations

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-cache</artifactId>
</dependency>
```

```java
@ApplicationScoped
public class ProdutoService {
    
    @CacheResult(cacheName = "produtos")
    public Produto buscar(Long id) {
        return Produto.findById(id);  // Só executa se não tem cache
    }
    
    @CacheInvalidate(cacheName = "produtos")
    public void atualizar(Long id, String nome) {
        Produto p = Produto.findById(id);
        p.nome = nome;
        p.persist();  // Invalida cache após update
    }
    
    @CacheResult(cacheName = "produtos", cacheKeyGenerator = CustomKeyGenerator.class)
    public Produto buscarPorSku(String sku) {
        return Produto.find("sku", sku).firstResult();
    }
    
    // Invalidate múltiplas chaves
    @CacheInvalidateAll(cacheName = "produtos")
    public void limparCache() {
        // Limpa todo cache de produtos
    }
}
```

### Custom Cache Key

```java
public class CustomKeyGenerator implements CacheKeyGenerator {
    @Override
    public Object generate(MethodInvocationContext context, Object[] params) {
        return params[0].toString().toLowerCase();
    }
}
```

## 🎯 Cache Patterns

```java
@ApplicationScoped
public class UsuarioService {
    
    @Inject
    RedisClient redis;
    
    // Cache-Aside
    public Uni<Usuario> buscar(Long id) {
        String key = "usuario:" + id;
        return redis.get(key)
            .onItem().ifNotNull()
                .transform(resp -> fromJson(resp.toString()))
            .onItem().ifNull().switchTo(() -> 
                Usuario.findById(id)
                    .onItem().ifNotNull()
                        .transform(user -> {
                            redis.set(key, toJson(user));
                            redis.expire(key, 300); // 5 min
                            return user;
                        })
            );
    }
    
    // Write-Through
    @WithTransaction
    public Uni<Usuario> salvar(Usuario usuario) {
        return usuario.persist()
            .onItem().transform(u -> {
                String key = "usuario:" + u.id;
                redis.set(key, toJson(u));
                redis.expire(key, 300);
                return u;
            });
    }
}
```

## ⚡ Redis com Mutiny

```java
// Pipeline (múltiplos comandos)
redis.batch(List.of(
    Request.cmd(Command.SET, "key1", "value1"),
    Request.cmd(Command.SET, "key2", "value2"),
    Request.cmd(Command.GET, "key1")
)).onItem().transform(responses -> {
    // responses = [OK, OK, value1]
    return responses;
});

// Pub/Sub
@Inject
io.vertx.mutiny.redis.client.Redis pubSub;

pubSub.subscribe("channel")
    .onItem().transformToMulti(msg -> 
        processarMensagem(msg))
    .subscribe().with(System.out::println);

// Publish
redis.publish("channel", "mensagem")
    .subscribe().with(count -> 
        System.out.println("Enviado para " + count + " subscribers"));
```

## 🎯 Boas Práticas

- Use Cache Annotations para casos simples
- Use RedisClient para controle fino
- Sempre defina TTL (expiração)
- Invalidate cache após writes
- Monitore hit/miss ratio
- Use chaves com prefixo: `app:entity:id`
- Serialize com JSON (Jackson)

## 🔗 Relacionado

- [[01 - Hibernate ORM com Panache]]
- [[00 - Persistencia MOC]]
