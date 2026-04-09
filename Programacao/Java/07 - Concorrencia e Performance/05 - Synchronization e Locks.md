---
aliases:
  - "Synchronization e Locks"
---
# Synchronization e Locks

> [[Threads Básico]] | [[Concurrent Collections]]

## 📖 Synchronized

```java
// Método synchronized (lock no this)
public synchronized void metodo() {
    // Só uma thread por vez
}

// Método estático (lock na Class)
public static synchronized void metodoEstatico() { }

// Bloco synchronized (lock no objeto especificado)
public void metodo() {
    synchronized (this) {
        // Seção crítica
    }
    
    synchronized (lock) {
        // Lock customizado
    }
}
```

## 🔒 ReentrantLock

```java
private final ReentrantLock lock = new ReentrantLock();

public void metodo() {
    lock.lock();
    try {
        // Seção crítica
    } finally {
        lock.unlock();  // Sempre no finally!
    }
}

// Com timeout
public boolean tryMetodo() throws InterruptedException {
    if (lock.tryLock(1, TimeUnit.SECONDS)) {
        try {
            // Seção crítica
            return true;
        } finally {
            lock.unlock();
        }
    }
    return false;  // Não conseguiu lock
}

// Fair lock (ordem de chegada)
ReentrantLock fair = new ReentrantLock(true);
```

## 📊 ReadWriteLock

```java
private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
private final Lock readLock = rwLock.readLock();
private final Lock writeLock = rwLock.writeLock();

private Map<String, String> cache = new HashMap<>();

public String get(String key) {
    readLock.lock();
    try {
        return cache.get(key);
    } finally {
        readLock.unlock();
    }
}

public void put(String key, String value) {
    writeLock.lock();  // Exclusivo
    try {
        cache.put(key, value);
    } finally {
        writeLock.unlock();
    }
}

// Múltiplas threads podem ler simultaneamente
// Escrita é exclusiva
```

### StampedLock (Java 8+)

```java
private final StampedLock sl = new StampedLock();
private double x, y;

// Write lock
public void move(double deltaX, double deltaY) {
    long stamp = sl.writeLock();
    try {
        x += deltaX;
        y += deltaY;
    } finally {
        sl.unlockWrite(stamp);
    }
}

// Optimistic read (pode falhar)
public double distance() {
    long stamp = sl.tryOptimisticRead();
    double currentX = x, currentY = y;
    
    if (!sl.validate(stamp)) {  // Verificou se mudou
        stamp = sl.readLock();
        try {
            currentX = x;
            currentY = y;
        } finally {
            sl.unlockRead(stamp);
        }
    }
    
    return Math.sqrt(currentX * currentX + currentY * currentY);
}

// Read lock (blocking)
public void print() {
    long stamp = sl.readLock();
    try {
        System.out.println(x + ", " + y);
    } finally {
        sl.unlockRead(stamp);
    }
}
```

## 🔄 Semaphore

```java
// Limita acessos concorrentes
Semaphore semaphore = new Semaphore(3);  // Máx 3 simultâneos

public void acessar() throws InterruptedException {
    semaphore.acquire();  // Espera permissão
    try {
        // Seção crítica (máx 3 threads)
    } finally {
        semaphore.release();  // Libera
    }
}

// Fair
Semaphore fair = new Semaphore(3, true);

// Timeout
if (semaphore.tryAcquire(1, TimeUnit.SECONDS)) {
    try {
        // trabalho
    } finally {
        semaphore.release();
    }
}
```

## 🚪 CountDownLatch

```java
// Espera N threads completarem
CountDownLatch latch = new CountDownLatch(5);

for (int i = 0; i < 5; i++) {
    executor.submit(() -> {
        try {
            tarefa();
        } finally {
            latch.countDown();  // Decrementa
        }
    });
}

latch.await();  // Espera chegar a zero
System.out.println("Todas completaram");

// Não pode reusar
```

## 🔄 CyclicBarrier

```java
// Espera N threads chegarem na barrier
CyclicBarrier barrier = new CyclicBarrier(3, () -> {
    System.out.println("Todos chegaram!");
});

for (int i = 0; i < 3; i++) {
    executor.submit(() -> {
        fase1();
        barrier.await();  // Espera outros
        fase2();
        barrier.await();  // Reusa!
        fase3();
    });
}

// Diferente de CountDownLatch: reutilizável
```

## 📬 Exchanger

```java
// Troca dados entre duas threads
Exchanger<List<String>> exchanger = new Exchanger<>();

executor.submit(() -> {
    List<String> dados = produzir();
    List<String> resposta = exchanger.exchange(dados);
    processar(resposta);
});

executor.submit(() -> {
    List<String> recebidos = exchanger.exchange(new ArrayList<>());
    List<String> resultado = processar(recebidos);
    exchanger.exchange(resultado);
});
```

## ⚡ Volatile

```java
// Garante visibilidade, não atomicidade
private volatile boolean running = true;

public void stop() {
    running = false;  // Visível para todas threads
}

public void run() {
    while (running) {
        // trabalho
    }
}

// Só para flags simples, não para contadores
// ❌ volatile int count++  // Não é atômico!
// ✅ AtomicInteger count
```

## 🎯 Boas Práticas

- Prefira `java.util.concurrent` a `synchronized`
- Use `ReentrantLock` para controle fino
- Sempre unlock no `finally`
- Use `ReadWriteLock` para leitura intensiva
- `ConcurrentHashMap` ao invés de HashMap sincronizado
- `AtomicXxx` para contadores
- Evite lock contention
- Documente política de thread-safety

## 🔗 Relacionado

- [[Threads Básico]]
- [[Concurrent Collections]]
- [[Virtual Threads]]
