---
aliases:
  - "Executors e Thread Pools"
---
# Executors e Thread Pools

> [[Threads Básico]] | [[CompletableFuture]]

## 📖 Executor Framework

Gerencia ciclo de vida de threads automaticamente.

## 🏗️ Criando Executors

```java
// Single thread
ExecutorService single = Executors.newSingleThreadExecutor();

// Pool fixo
ExecutorService fixed = Executors.newFixedThreadPool(10);

// Cached (cresce conforme necessidade)
ExecutorService cached = Executors.newCachedThreadPool();

// Scheduled
ScheduledExecutorService scheduled = Executors.newScheduledThreadPool(5);

// Work Stealing (Java 8+)
ExecutorService workStealing = Executors.newWorkStealingPool();

// Java 21: Virtual Threads
ExecutorService virtual = Executors.newVirtualThreadPerTaskExecutor();
```

## 📋 Usando ExecutorService

```java
ExecutorService executor = Executors.newFixedThreadPool(5);

// Submit Runnable
Future<?> future = executor.submit(() -> {
    System.out.println("Executando");
});

// Submit Callable (com retorno)
Future<String> future = executor.submit(() -> {
    return "Resultado";
});

// Obter resultado
String resultado = future.get();  // Bloqueia
String resultado = future.get(1, TimeUnit.SECONDS);  // Com timeout

// Verificar
future.isDone();       // Terminou?
future.isCancelled();  // Foi cancelado?
future.cancel(true);   // Cancela (interrupt se running)

// Shutdown
executor.shutdown();  // Não aceita novas tarefas, espera existentes
executor.shutdownNow();  // Tenta parar imediatamente

// Aguardar término
if (executor.awaitTermination(60, TimeUnit.SECONDS)) {
    System.out.println("Terminou OK");
}

// try-with-resources (Java 19+)
try (var executor = Executors.newFixedThreadPool(5)) {
    executor.submit(() -> trabalho());
}
// Auto shutdown
```

## 📊 invokeAll e invokeAny

```java
List<Callable<String>> tasks = List.of(
    () -> "Task 1",
    () -> "Task 2",
    () -> "Task 3"
);

// Invoke All (espera todas)
List<Future<String>> futures = executor.invokeAll(tasks);
for (var f : futures) {
    System.out.println(f.get());
}

// Com timeout
List<Future<String>> futures = executor.invokeAll(tasks, 5, TimeUnit.SECONDS);

// Invoke Any (retorna quando primeira completa)
String primeiro = executor.invokeAny(tasks);
```

## ⏰ ScheduledExecutorService

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(3);

// Executar uma vez após delay
scheduler.schedule(() -> tarefa(), 5, TimeUnit.SECONDS);

// Executar periodicamente (rate fixo)
ScheduledFuture<?> periodic = scheduler.scheduleAtFixedRate(
    () -> System.out.println("Tick"),
    0,           // Delay inicial
    1,           // Período
    TimeUnit.SECONDS
);

// Executar com delay entre execuções (delay fixo)
scheduler.scheduleWithFixedDelay(
    () -> tarefa(),
    0,           // Delay inicial
    2,           // Delay entre execuções
    TimeUnit.SECONDS
);

// Cancelar
periodic.cancel(false);
```

## 🔄 CompletableFuture com Executors

```java
ExecutorService executor = Executors.newFixedThreadPool(10);

CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    return buscarDados();
}, executor);

future.thenAccept(dados -> processar(dados));

// Sempre forneça executor (não use ForkJoin comum)
```

## 🎯 Thread Pool Sizing

```java
// I/O-bound
int poolSize = numeroDeCores * 2;

// CPU-bound
int poolSize = numeroDeCores + 1;

// Misto
// Separe em pools diferentes

// Obter cores
int cores = Runtime.getRuntime().availableProcessors();
```

## 📊 Custom ThreadPoolExecutor

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    5,              // corePoolSize
    20,             // maximumPoolSize
    60L,            // keepAliveTime
    TimeUnit.SECONDS,
    new LinkedBlockingQueue<>(100),  // workQueue
    new ThreadFactory() {
        private int count = 0;
        @Override
        public Thread newThread(Runnable r) {
            Thread t = new Thread(r);
            t.setName("pool-" + count++);
            t.setDaemon(false);
            return t;
        }
    },
    new ThreadPoolExecutor.CallerRunsPolicy()  // rejectionHandler
);

// Políticas de rejeição
// CallerRunsPolicy: Executa na thread que submitou
// AbortPolicy: Lança RejectedExecutionException (default)
// DiscardPolicy: Silenciosamente descarta
// DiscardOldestPolicy: Descarta mais antiga
```

## 📈 Monitoramento

```java
ThreadPoolExecutor executor = (ThreadPoolExecutor) Executors.newFixedThreadPool(10);

executor.getPoolSize();        // Threads atuais
executor.getCorePoolSize();    // Core threads
executor.getMaximumPoolSize(); // Máximo
executor.getQueue().size();    // Tarefas na fila
executor.getCompletedTaskCount();  // Completadas
executor.getActiveCount();     // Executando agora
```

## ⚠️ Problemas Comuns

### Thread Leak

```java
// ❌ Criando threads sem controle
while (true) {
    new Thread(() -> tarefa()).start();
    // Vaza memória, eventualmente OOM
}

// ✅ Com executor
ExecutorService executor = Executors.newFixedThreadPool(10);
while (true) {
    executor.submit(() -> tarefa());
}
```

### Não shutdown

```java
// ❌ JVM não sai
ExecutorService executor = Executors.newFixedThreadPool(5);
executor.submit(() -> tarefa());
// Esqueceu shutdown

// ✅ try-with-resources
try (var executor = Executors.newFixedThreadPool(5)) {
    executor.submit(() -> tarefa());
}

// ✅ Ou shutdown manual
try {
    executor.submit(() -> tarefa());
} finally {
    executor.shutdown();
}
```

## 🎯 Boas Práticas

- Sempre use ExecutorService, não threads manuais
- Forneça ThreadFactory customizado
- Use try-with-resources para shutdown automático
- Size pools baseado no tipo de carga (I/O vs CPU)
- Monitore fila e tamanho do pool
- Prefira Virtual Threads para I/O-bound
- Evite `Executors.newCachedThreadPool()` (unbounded)
- Use `CallerRunsPolicy` para backpressure

## 🔗 Relacionado

- [[Threads Básico]]
- [[CompletableFuture]]
- [[Virtual Threads]]
