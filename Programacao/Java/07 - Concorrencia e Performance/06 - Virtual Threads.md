---
aliases:
  - "Virtual Threads"
---
# Virtual Threads

> [[Java Moderno 17-21]] | [[Concorrência e Performance MOC]]

## 📖 Virtual Threads (Java 21)

Threads leves gerenciadas pela JVM, não pelo SO. Permitem milhões de threads concorrentes.

```java
// Criar e iniciar
Thread.startVirtualThread(() -> {
    System.out.println("Hello da virtual thread!");
});

// Builder
Thread vt = Thread.ofVirtual()
    .name("worker")
    .start(() -> System.out.println("Hello"));

// Com factory para executor
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> tarefa());
    executor.submit(() -> outraTarefa());
}
```

## 📊 Virtual vs Platform

| Aspecto | Platform | Virtual |
|---------|----------|---------|
| Memória | 1MB stack | KB inicial |
| Gerenciamento | SO | JVM |
| Escala | Milhares | Milhões |
| Ideal | CPU-bound | I/O-bound |
| Custo | Alto | Baixo |

## 🎯 Quando Usar

```java
// ✅ I/O-bound (perfeito)
executor.submit(() -> {
    HttpClient client = HttpClient.newHttpClient();
    HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create(url))
        .build();
    return client.send(request, BodyHandlers.ofString()).body();
});

// ❌ CPU-bound (use platform)
ExecutorService cpuExecutor = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors()
);
```

## ⚠️ Pinning

```java
// Causa pinning (evitar)
synchronized (lock) {
    Thread.sleep(1000);  // Pinned!
    inputStream.read();  // Pinned!
}

// Use ReentrantLock
ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    Thread.sleep(1000);  // Unmount (OK)
} finally {
    lock.unlock();
}

// Detectar pinning
// java -Djdk.tracePinnedThreads=short
```

## 🎯 Boas Práticas

- Use para I/O-bound (HTTP, DB, files)
- Código síncrono normal (sem CompletableFuture)
- Evite `synchronized` (use `ReentrantLock`)
- Não reuse threads (crie por tarefa)
- Monitore pinning em produção
- Size: ilimitado para I/O

## 🔗 Relacionado

- [[Java Moderno 17-21]]
- [[Executors e Thread Pools]]
- [[CompletableFuture]]
