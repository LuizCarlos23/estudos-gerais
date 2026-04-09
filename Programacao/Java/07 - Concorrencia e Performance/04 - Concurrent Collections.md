---
aliases:
  - "Concurrent Collections"
---
# Concurrent Collections

> [[Concorrência e Performance MOC]] | [[Collections e Generics MOC]]

## 📖 Coleções Thread-Safe

Coleções para acesso concorrente sem sincronização externa.

## 🏗️ ConcurrentHashMap

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();

// Operações atômicas
map.putIfAbsent("A", 1);
map.compute("A", (k, v) -> v == null ? 1 : v + 1);
map.merge("A", 1, Integer::sum);

// Bulk operations
map.forEach(1000, (k, v) -> System.out.println(k + "=" + v));
map.reduceValues(1000, Integer::sum);
map.searchValues(1000, v -> v > 10);

// Stream
map.keySet().parallelStream().forEach(System.out::println);

// Segmentado (não bloqueia tudo)
// Múltiplas threads podem ler simultaneamente
// Escritas em chaves diferentes não bloqueiam entre si
```

## 📋 CopyOnWriteArrayList

```java
// Cria nova cópia em cada modificação
CopyOnWriteArrayList<String> lista = new CopyOnWriteArrayList<>();

lista.add("A");
lista.add("B");
lista.addIfAbsent("A");  // Não adiciona duplicata

// Iterator não falha com ConcurrentModificationException
for (String item : lista) {
    lista.add("C");  // OK durante iteração
}

// Uso: muitas leituras, poucas escritas
```

## 📊 ConcurrentLinkedQueue

```java
// Fila não-bloqueante
Queue<String> queue = new ConcurrentLinkedQueue<>();

queue.add("A");
queue.offer("B");
String head = queue.poll();
String peek = queue.peek();

// Lock-free, thread-safe
```

## 🔄 BlockingQueue

```java
// Fila bloqueante (producer-consumer)
BlockingQueue<String> queue = new ArrayBlockingQueue<>(100);

// Producer
queue.put("item");  // Bloqueia se cheia
queue.offer("item", 1, TimeUnit.SECONDS);  // Timeout

// Consumer
String item = queue.take();  // Bloqueia se vazia
item = queue.poll(1, TimeUnit.SECONDS);  // Timeout

// Implementações
BlockingQueue<String> array = new ArrayBlockingQueue<>(100);  // Capacity fixo
BlockingQueue<String> linked = new LinkedBlockingQueue<>();   // Opcionalmente unbounded
BlockingQueue<String> priority = new PriorityBlockingQueue<>();  // Ordenada
BlockingQueue<String> delay = new DelayQueue<>();  // Baseado em tempo
BlockingQueue<String> synchronous = new SynchronousQueue<>();  // Handoff direto
```

## 📚 BlockingDeque

```java
// Deque bloqueante
BlockingDeque<String> deque = new LinkedBlockingDeque<>();

deque.putFirst("A");
deque.putLast("Z");
String first = deque.takeFirst();
String last = deque.takeLast();
```

## 🔒 Concurrent Collections vs Synchronized

```java
// ❌ Synchronized (bloqueia tudo)
List<String> lista = Collections.synchronizedList(new ArrayList<>());

// ✅ Concurrent (mais eficiente)
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
CopyOnWriteArrayList<String> lista = new CopyOnWriteArrayList<>();
ConcurrentLinkedQueue<String> queue = new ConcurrentLinkedQueue<>();
```

## 📊 TransferQueue

```java
// Producer espera consumer
TransferQueue<String> queue = new LinkedTransferQueue<>();

// Producer
queue.transfer("item");  // Bloqueia até consumer pegar

// Consumer
String item = queue.take();

// Útil para handoff direto
```

## 🎯 Atomic Variables

```java
// Primitivos atômicos
AtomicInteger count = new AtomicInteger(0);
count.incrementAndGet();
count.addAndGet(10);
count.compareAndSet(10, 20);

AtomicLong counter = new AtomicLong(0);
counter.incrementAndGet();

AtomicBoolean flag = new AtomicBoolean(false);
flag.compareAndSet(false, true);

// References
AtomicReference<String> ref = new AtomicReference<>("valor");
ref.compareAndSet("valor", "novo");

// Arrays
AtomicIntegerArray array = new AtomicIntegerArray(10);
array.getAndIncrement(0);

// Updaters (campos)
AtomicIntegerFieldUpdater<Pessoa> updater = 
    AtomicIntegerFieldUpdater.newUpdater(Pessoa.class, "idade");
updater.incrementAndGet(pessoa);
```

### LongAdder (Alta Concorrência)

```java
// Melhor que AtomicLong para muitas threads
LongAdder adder = new LongAdder();

adder.increment();
adder.add(10);
long total = adder.sum();

// LongAccumulator (custom operation)
LongAccumulator acc = new LongAccumulator(Long::sum, 0);
acc.accumulate(10);
acc.accumulate(20);
long result = acc.get();
```

## 🎯 Boas Práticas

- Use `ConcurrentHashMap` para maps concorrentes
- Use `CopyOnWriteArrayList` para leitura intensiva
- Use `BlockingQueue` para producer-consumer
- Prefira `LongAdder` a `AtomicLong` em alta concorrência
- Evite `Collections.synchronizedX` (legado)
- Entenda trade-off: consistência vs performance
- Use `compute`, `merge` para operações atômicas

## 🔗 Relacionado

- [[Collections e Generics MOC]]
- [[Synchronization e Locks]]
- [[Concorrência e Performance MOC]]
