---
aliases:
  - "Virtual Threads"
---
# Virtual Threads

> [[Java Moderno 17-21 MOC]] | [[Concorrência e Performance]]

## 📖 O que são Virtual Threads? (Java 21)

Virtual threads são **threads leves** gerenciadas pela JVM, não pelo SO. Permitem milhões de threads concorrentes.

```java
// Thread tradicional (platform thread)
Thread thread = new Thread(() -> {
    System.out.println("Hello da thread!");
});
thread.start();

// Virtual thread (Java 21)
Thread virtual = Thread.startVirtualThread(() -> {
    System.out.println("Hello da virtual thread!");
});

// Builder
Thread vt = Thread.ofVirtual()
    .name("minha-virtual")
    .start(() -> System.out.println("Hello!"));

// Factory para executors
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
```

## 📊 Platform vs Virtual

| Aspecto | Platform Thread | Virtual Thread |
|---------|----------------|----------------|
| Stack | 1MB fixo | Dinâmico (KB inicial) |
| Gerenciamento | SO (kernel) | JVM (user-space) |
| Custo | Alto (memória + CPU) | Baixo |
| Escala | Milhares | Milhões |
| Mapeamento | 1:1 com OS thread | M:N (many carrier threads) |
| Uso ideal | CPU-bound | I/O-bound |

## 🏗️ Criando Virtual Threads

```java
// startVirtualThread (mais simples)
Thread.startVirtualThread(() -> {
    System.out.println(Thread.currentThread());
});

// Thread.ofVirtual()
Thread vt = Thread.ofVirtual()
    .name("worker-%d")
    .unstarted(() -> System.out.println("Hello"));
vt.start();

// Com uncaught exception handler
Thread vt = Thread.ofVirtual()
    .name("erro")
    .uncaughtExceptionHandler((t, e) -> 
        System.err.println("Erro em " + t.getName() + ": " + e))
    .start(() -> {
        throw new RuntimeException("Ops!");
    });
```

## 🔄 ExecutorService com Virtual Threads

```java
// Factory dedicada
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    
    // Submit individual
    executor.submit(() -> {
        System.out.println("Processando...");
    });
    
    // Múltiplas tarefas
    List<Callable<String>> tasks = List.of(
        () -> "Task 1",
        () -> "Task 2",
        () -> "Task 3"
    );
    List<Future<String>> futures = executor.invokeAll(tasks);
    
    // Invoke all com timeout
    List<Future<String>> results = executor.invokeAll(tasks, 5, TimeUnit.SECONDS);
    
    // Invoke any (primeiro a completar)
    String primeiro = executor.invokeAny(tasks);
}
// try-with-resources faz shutdown + await termination
```

### Estruturado com ScopedValue (Preview Java 20, Standard 21+)

```java
// ScopedValue para dados compartilhados
static final ScopedValue<Usuario> USUARIO = ScopedValue.newInstance();

Usuario user = new Usuario("João");

ScopedValue.where(USUARIO, user).run(() -> {
    // Código com acesso ao usuário
    Usuario current = USUARIO.get();
    System.out.println(current.nome());
});

// Em múltiplas threads
ScopedValue.where(USUARIO, user).run(() -> {
    try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
        executor.submit(() -> {
            // Herda o ScopedValue
            Usuario u = USUARIO.get();
            processar(u);
        });
    }
});
```

## 🎯 Casos de Uso

### Servidor Web

```java
// Antes (thread pool limitado)
ExecutorService pool = Executors.newFixedThreadPool(200);

// Depois (virtual threads, ilimitado)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    ServerSocket server = new ServerSocket(8080);
    
    while (true) {
        Socket client = server.accept();
        executor.submit(() -> handleRequest(client));
    }
}

// Cada requisição ganha uma virtual thread
// Bloquear em I/O é barato!
```

### Múltiplas Chamadas HTTP

```java
// Antes: CompletableFuture com pool limitado
// Depois: virtual threads + código síncrono

List<String> urls = List.of("url1", "url2", "url3");

try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<String>> futures = urls.stream()
        .map(url -> executor.submit(() -> {
            // Código síncrono normal
            HttpClient client = HttpClient.newHttpClient();
            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url))
                .build();
            return client.send(request, BodyHandlers.ofString())
                .body();
        }))
        .toList();
    
    for (var future : futures) {
        String response = future.get();
        processar(response);
    }
}
```

### Database Queries

```java
// Cada query em virtual thread
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<List<Usuario>>> futures = new ArrayList<>();
    
    for (Long id : ids) {
        futures.add(executor.submit(() -> {
            // JDBC síncrono normal
            return repository.buscarPorId(id);
        }));
    }
    
    for (var future : futures) {
        Usuario user = future.get();
        processar(user);
    }
}
```

## ⚠️ Pontos Importantes

### Quando NÃO usar

```java
// ❌ CPU-bound (use platform threads)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> {
        // Cálculo pesado
        calcularPi(1000000000);
    });
}

// ✅ I/O-bound (perfeito)
executor.submit(() -> {
    // Espera por rede, disco, etc.
    httpClient.send(request);
});
```

### Pinning

Virtual threads podem **pinar** no carrier thread em certos casos:

```java
// Pinning (bloqueia carrier thread)
synchronized (lock) {
    Thread.sleep(1000);  // Pinned!
}

// Sem pinning
ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    Thread.sleep(1000);  // Unmount (OK)
} finally {
    lock.unlock();
}
```

**Causas de pinning:**
- `synchronized` blocks + I/O
- `synchronized` + `Thread.sleep()`

**Detecção:**
```bash
java -Djdk.tracePinnedThreads=short ...
java -Djdk.tracePinnedThreads=full ...
```

### ThreadLocal

```java
// ThreadLocal funciona, mas cuidado
ThreadLocal<String> local = ThreadLocal.withInitial(() -> "valor");

// Cada virtual thread tem seu próprio valor
// Mas muitos ThreadLocals = memory pressure
```

## 📊 Benchmark

```java
// Platform threads (limitado)
ExecutorService fixed = Executors.newFixedThreadPool(200);
long start = System.currentTimeMillis();
for (int i = 0; i < 10000; i++) {
    fixed.submit(() -> {
        Thread.sleep(100);  // Simula I/O
    });
}
// Tempo: ~5000ms (200 threads * batches)

// Virtual threads
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    long start = System.currentTimeMillis();
    for (int i = 0; i < 10000; i++) {
        executor.submit(() -> {
            Thread.sleep(100);
        });
    }
}
// Tempo: ~150ms (todas concorrentes)
```

## 🎯 Migração de Platform para Virtual

```java
// Antes
ExecutorService executor = Executors.newCachedThreadPool();
// ou
ExecutorService executor = new ThreadPoolExecutor(
    0, Integer.MAX_VALUE, 60L, TimeUnit.SECONDS,
    new SynchronousQueue<>()
);

// Depois
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
```

## 🎯 Boas Práticas

- Use virtual threads para I/O-bound
- Evite `synchronized` (use `ReentrantLock`)
- Não reuse virtual threads (crie por tarefa)
- Código síncrono normal, sem CompletableFuture
- Monitore pinning em produção
- ThreadLocal com moderação
- Use try-with-resources para executor
- Não use para CPU-bound (use platform threads)

## 🔗 Relacionado

- [[Concorrência e Performance]]
- [[CompletableFuture]]
- [[Java Moderno 17-21 MOC]]
