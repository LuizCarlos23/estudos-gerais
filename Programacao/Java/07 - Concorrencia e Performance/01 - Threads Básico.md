---
aliases:
  - "Threads Básico"
---
# Threads Básico

> [[Concorrência e Performance MOC]] | [[Executors e Thread Pools]]

## 📖 O que são Threads?

Threads são linhas de execução independentes dentro de um processo.

## 🏗️ Criando Threads

### Estendendo Thread

```java
public class MinhaThread extends Thread {
    @Override
    public void run() {
        System.out.println("Executando na thread");
    }
}

// Uso
MinhaThread thread = new MinhaThread();
thread.start();  // Não chame run()!
```

### Implementando Runnable

```java
public class MinhaTarefa implements Runnable {
    @Override
    public void run() {
        System.out.println("Executando runnable");
    }
}

// Uso
Thread thread = new Thread(new MinhaTarefa());
thread.start();

// Lambda
Thread t = new Thread(() -> System.out.println("Hello!"));
t.start();
```

## 🎭 Métodos Principais

```java
Thread t = new Thread(() -> {
    for (int i = 0; i < 10; i++) {
        System.out.println(i);
        try {
            Thread.sleep(100);  // Pausa 100ms
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();  // Restaura flag
            return;
        }
    }
});

// Controle
t.start();           // Inicia execução
t.join();            // Espera terminar
t.join(1000);        // Espera máx 1s
t.interrupt();       // Solicita interrupção
t.isAlive();         // Está executando?
t.getState();        // Estado atual

// Thread atual
Thread current = Thread.currentThread();
current.getName();   // Nome
current.getId();     // ID única
current.getPriority(); // Prioridade (1-10)
```

## 📊 Estados da Thread

```
NEW → RUNNABLE → BLOCKED/WAITING/TIMED_WAITING → TERMINATED
```

```java
Thread.State state = thread.getState();

switch (state) {
    case NEW -> "Ainda não iniciou";
    case RUNNABLE -> "Executando ou pronto";
    case BLOCKED -> "Esperando monitor lock";
    case WAITING -> "Esperando indefinidamente";
    case TIMED_WAITING -> "Esperando com timeout";
    case TERMINATED -> "Finalizada";
}
```

## 🔒 Interrupção

```java
Thread worker = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        try {
            // Trabalho
            processar();
            
            // Ou verifica flag
            if (Thread.interrupted()) {
                break;  // Limpa flag e sai
            }
        } catch (InterruptedException e) {
            // Thread foi interrompida durante sleep/wait
            Thread.currentThread().interrupt();  // Restaura flag
            break;
        }
    }
    System.out.println("Thread encerrada");
});

worker.start();

// Solicitar parada
worker.interrupt();
```

### Pattern Cooperativo

```java
public class Tarefa implements Runnable {
    @Override
    public void run() {
        try {
            while (!Thread.currentThread().isInterrupted()) {
                tarefa();
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            limpar();
        }
    }
}
```

## 🎯 Daemon Threads

```java
Thread daemon = new Thread(() -> {
    while (true) {
        // Background task
        cleanup();
        Thread.sleep(1000);
    }
});
daemon.setDaemon(true);  // Antes de start()
daemon.start();

// Daemon morre quando todas user threads terminam
// Não bloqueia JVM de sair
```

## 📊 Prioridade

```java
t.setPriority(Thread.MIN_PRIORITY);     // 1
t.setPriority(Thread.NORM_PRIORITY);    // 5 (default)
t.setPriority(Thread.MAX_PRIORITY);     // 10

// Hint para scheduler, não garantia
```

## ⚠️ Problemas Comuns

### Race Condition

```java
// ❌ NÃO THREAD-SAFE
public class Contador {
    private int count = 0;
    
    public void incrementar() {
        count++;  // Read-modify-write (não atômico!)
    }
}

// ✅ THREAD-SAFE
public class ContadorSeguro {
    private final AtomicInteger count = new AtomicInteger(0);
    
    public void incrementar() {
        count.incrementAndGet();  // Atômico
    }
}
```

### Deadlock

```java
// Dois threads, dois locks
Object lock1 = new Object();
Object lock2 = new Object();

Thread t1 = new Thread(() -> {
    synchronized (lock1) {
        Thread.sleep(100);
        synchronized (lock2) {  // Espera lock2
            System.out.println("T1");
        }
    }
});

Thread t2 = new Thread(() -> {
    synchronized (lock2) {
        Thread.sleep(100);
        synchronized (lock1) {  // Espera lock1
            System.out.println("T2");
        }
    }
});

t1.start();
t2.start();
// DEADLOCK! T1 tem lock1, espera lock2. T2 tem lock2, espera lock1.
```

### Visibility

```java
// ❌ Pode não ver atualização
public class Shared {
    private boolean flag = true;
    
    public void stop() { flag = false; }
    public void run() { while (flag) { } }
}

// ✅ volatile garante visibilidade
public class Shared {
    private volatile boolean flag = true;
}
```

## 🎯 Boas Práticas

- Prefira `ExecutorService` a threads manuais
- Use `InterruptedException` corretamente
- Restaure flag de interrupção
- Evite estado compartilhado
- Use `volatile` para visibilidade simples
- Use `AtomicXxx` para contadores
- Evite `stop()`, `suspend()`, `resume()` (deprecated)
- Daemon threads para tarefas de background

## 🔗 Relacionado

- [[Executors e Thread Pools]]
- [[Synchronization e Locks]]
- [[Virtual Threads]]
