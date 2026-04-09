---
aliases:
  - "CompletableFuture"
---
# CompletableFuture

> [[Executors e Thread Pools]] | [[Concorrência e Performance MOC]]

## 📖 CompletableFuture

Future melhorado com composição e encadeamento assíncrono.

```java
// Criar
CompletableFuture<String> future = new CompletableFuture<>();
future.complete("Resultado");  // Completa manualmente

// Supply async
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    return buscarDados();
});

// Com executor customizado
ExecutorService executor = Executors.newFixedThreadPool(10);
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    return buscarDados();
}, executor);
```

## 🔗 Encadeamento

### thenApply (transforma)

```java
CompletableFuture<Integer> future = CompletableFuture
    .supplyAsync(() -> "123")
    .thenApply(String::parseInt)
    .thenApply(n -> n * 2);

future.thenAccept(System.out::println);  // 246
```

### thenAccept (consume)

```java
CompletableFuture<Void> future = CompletableFuture
    .supplyAsync(() -> buscarUsuario(id))
    .thenAccept(user -> salvarLog(user));
```

### thenRun (sem dados)

```java
CompletableFuture<Void> future = CompletableFuture
    .supplyAsync(() -> processar())
    .thenRun(() -> System.out.println("Completo!"));
```

## 🔄 Composição

### thenCombine (combina dois)

```java
CompletableFuture<String> userFuture = CompletableFuture.supplyAsync(() -> buscarUsuario(id));
CompletableFuture<List<Pedido>> pedidosFuture = CompletableFuture.supplyAsync(() -> buscarPedidos(id));

CompletableFuture<String> combined = userFuture.thenCombine(pedidosFuture, (user, pedidos) -> {
    return user.nome() + " tem " + pedidos.size() + " pedidos";
});
```

### thenCompose (flatMap)

```java
// Quando próximo step também retorna CompletableFuture
CompletableFuture<Usuario> userFuture = CompletableFuture.supplyAsync(() -> buscarUsuario(id));

CompletableFuture<List<Pedido>> pedidosFuture = userFuture.thenCompose(user -> 
    buscarPedidosAsync(user.id())
);
```

### allOf (espera todos)

```java
CompletableFuture<String> f1 = CompletableFuture.supplyAsync(() -> "A");
CompletableFuture<String> f2 = CompletableFuture.supplyAsync(() -> "B");
CompletableFuture<String> f3 = CompletableFuture.supplyAsync(() -> "C");

CompletableFuture<Void> all = CompletableFuture.allOf(f1, f2, f3);

all.thenRun(() -> {
    String r1 = f1.join();
    String r2 = f2.join();
    String r3 = f3.join();
    System.out.println(r1 + r2 + r3);
});

// Lista de futures
List<CompletableFuture<String>> futures = ids.stream()
    .map(id -> CompletableFuture.supplyAsync(() -> buscar(id)))
    .toList();

CompletableFuture<Void> all = CompletableFuture.allOf(
    futures.toArray(CompletableFuture[]::new)
);

CompletableFuture<List<String>> results = all.thenApply(v -> 
    futures.stream().map(CompletableFuture::join).toList()
);
```

### anyOf (primeiro a completar)

```java
CompletableFuture<String> f1 = CompletableFuture.supplyAsync(() -> buscarFonte1());
CompletableFuture<String> f2 = CompletableFuture.supplyAsync(() -> buscarFonte2());

CompletableFuture<Object> first = CompletableFuture.anyOf(f1, f2);

first.thenAccept(result -> System.out.println("Primeiro: " + result));
```

## ⚡ Exception Handling

```java
CompletableFuture<String> future = CompletableFuture
    .supplyAsync(() -> {
        if (true) throw new RuntimeException("Erro!");
        return "OK";
    })
    .exceptionally(ex -> "Fallback: " + ex.getMessage())
    .thenApply(String::toUpperCase);

// Handle (como try-catch-finally)
future.handle((result, ex) -> {
    if (ex != null) {
        System.err.println("Erro: " + ex.getMessage());
        return "Valor padrão";
    }
    return result.toUpperCase();
});

// whenComplete (não modifica resultado)
future.whenComplete((result, ex) -> {
    if (ex != null) {
        log.error("Erro", ex);
    } else {
        log.info("Sucesso: " + result);
    }
});
```

## ⏰ Timeout

```java
CompletableFuture<String> future = CompletableFuture
    .supplyAsync(() -> buscarLento())
    .orTimeout(5, TimeUnit.SECONDS)
    .exceptionally(ex -> "Timeout ou erro");

// Completar com default após timeout
CompletableFuture<String> future = CompletableFuture
    .supplyAsync(() -> buscarLento())
    .completeOnTimeout("fallback", 5, TimeUnit.SECONDS);
```

## 🎯 Métodos Úteis

```java
// Join (como get, mas unchecked exception)
String result = future.join();

// get com timeout
String result = future.get(5, TimeUnit.SECONDS);

// isDone, isCancelled, isCompletedExceptionally
if (future.isDone()) { }

// completeExceptionally
future.completeExceptionally(new RuntimeException("Falha"));

// obtrudeValue / obtrudeException (forçar completo)
future.obtrudeValue("valor forçado");
```

## 📊 Async Methods

```java
// Com executor próprio
Executor executor = Executors.newFixedThreadPool(10);

CompletableFuture<String> future = CompletableFuture
    .supplyAsync(() -> "dados")
    .thenApplyAsync(String::toUpperCase, executor)
    .thenAcceptAsync(s -> System.out.println(s), executor);

// Sempre forneça executor para evitar ForkJoinPool comum
```

## 🎯 Patterns

### Retry

```java
public <T> CompletableFuture<T> retry(Supplier<T> task, int maxRetries) {
    return CompletableFuture.supplyAsync(task)
        .exceptionallyCompose(ex -> {
            if (maxRetries > 0) {
                return retry(task, maxRetries - 1);
            }
            return CompletableFuture.failedFuture(ex);
        });
}

// Uso
retry(() -> buscarAPI(), 3).thenAccept(System.out::println);
```

### Circuit Breaker Simples

```java
public class CircuitBreaker<T> {
    private volatile int failures = 0;
    private volatile boolean open = false;
    
    public CompletableFuture<T> call(Supplier<T> task) {
        if (open) {
            return CompletableFuture.failedFuture(new RuntimeException("Circuit open"));
        }
        
        return CompletableFuture.supplyAsync(task)
            .whenComplete((result, ex) -> {
                if (ex != null) {
                    failures++;
                    if (failures > 5) open = true;
                } else {
                    failures = 0;
                }
            });
    }
}
```

### Fan-out / Fan-in

```java
// Fan-out: disparar múltiplas
List<CompletableFuture<Produto>> futures = ids.stream()
    .map(id -> CompletableFuture.supplyAsync(() -> buscarProduto(id)))
    .toList();

// Fan-in: combinar resultados
CompletableFuture<List<Produto>> all = CompletableFuture.allOf(
        futures.toArray(CompletableFuture[]::new))
    .thenApply(v -> futures.stream().map(CompletableFuture::join).toList());

all.thenAccept(produtos -> System.out.println("Encontrados: " + produtos.size()));
```

## 🎯 Boas Práticas

- Sempre forneça Executor customizado
- Use `thenCompose` para calls assíncronas encadeadas
- Use `thenCombine` para combinar futures independentes
- Prefira `join()` a `get()` quando não precisa de checked exception
- Handle exceptions com `exceptionally` ou `handle`
- Use `allOf` para fan-out patterns
- Timeout sempre em operações externas
- Não use ForkJoinPool comum para I/O

## 🔗 Relacionado

- [[Executors e Thread Pools]]
- [[Virtual Threads]]
- [[Concorrência e Performance MOC]]
