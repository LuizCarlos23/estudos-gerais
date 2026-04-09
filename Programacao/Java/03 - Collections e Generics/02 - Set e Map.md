---
aliases:
  - "Set e Map"
---
# Set e Map

> [[Interface Collection e List]] | [[Collections e Generics MOC]]

## 📖 Set

Coleção que **NÃO permite duplicatas**.

### HashSet

Baseado em hash table. **Sem garantia de ordem**.

```java
Set<String> set = new HashSet<>();

set.add("Ana");
set.add("Bob");
set.add("Ana");  // Ignorado (duplicata)

set.size();           // 2
set.contains("Ana");  // true
set.remove("Bob");

// Iteração (ordem não garantida)
for (String nome : set) {
    System.out.println(nome);
}

// Capacidade inicial e load factor
Set<String> grande = new HashSet<>(100, 0.75f);
```

### LinkedHashSet

Mantém **ordem de inserção**.

```java
Set<String> set = new LinkedHashSet<>();
set.add("C");
set.add("A");
set.add("B");

// Itera na ordem de inserção: C, A, B
for (String s : set) {
    System.out.println(s);
}
```

### TreeSet

Elementos **ordenados** naturalmente ou por comparator.

```java
Set<Integer> set = new TreeSet<>();
set.add(5);
set.add(2);
set.add(8);
set.add(1);

// Ordem natural: 1, 2, 5, 8
for (int n : set) {
    System.out.println(n);
}

// Operações de navegação
TreeSet<Integer> tree = new TreeSet<>(Set.of(1, 3, 5, 7, 9));
tree.first();       // 1
tree.last();        // 9
tree.lower(6);      // 5 (menor que 6)
tree.higher(6);     // 7 (maior que 6)
tree.floor(5);      // 5 (menor ou igual)
tree.ceiling(5);    // 5 (maior ou igual)
tree.subSet(3, 8);  // [3, 5, 7]
tree.headSet(5);    // [1, 3]
tree.tailSet(5);    // [5, 7, 9]

// Custom comparator
Set<String> set2 = new TreeSet<>(Comparator.reverseOrder());
```

### Operações com Set

```java
Set<Integer> a = Set.of(1, 2, 3, 4);
Set<Integer> b = Set.of(3, 4, 5, 6);

// União
Set<Integer> uniao = new HashSet<>(a);
uniao.addAll(b);  // {1, 2, 3, 4, 5, 6}

// Interseção
Set<Integer> inter = new HashSet<>(a);
inter.retainAll(b);  // {3, 4}

// Diferença
Set<Integer> diff = new HashSet<>(a);
diff.removeAll(b);  // {1, 2}

// Set.of() - Imutável (Java 9+)
Set<String> fixo = Set.of("A", "B", "C");
```

## 📖 Map

Coleção de **pares chave-valor**. Chaves são únicas.

### HashMap

**Sem garantia de ordem**, O(1) para busca.

```java
Map<String, Integer> mapa = new HashMap<>();

// Operações básicas
mapa.put("Ana", 25);
mapa.put("Bob", 30);
mapa.put("Carol", 28);

mapa.get("Ana");         // 25
mapa.get("João");        // null
mapa.getOrDefault("João", 0);  // 0 (default)

mapa.containsKey("Ana"); // true
mapa.containsValue(30);  // true
mapa.size();             // 3
mapa.isEmpty();          // false

mapa.remove("Bob");

// Iteração
for (String chave : mapa.keySet()) {
    System.out.println(chave + ": " + mapa.get(chave));
}

for (Integer valor : mapa.values()) {
    System.out.println(valor);
}

for (Map.Entry<String, Integer> entry : mapa.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}

// Java 8+
mapa.forEach((k, v) -> System.out.println(k + " = " + v));
```

### LinkedHashMap

Mantém **ordem de inserção**.

```java
Map<String, Integer> mapa = new LinkedHashMap<>();
mapa.put("C", 3);
mapa.put("A", 1);
mapa.put("B", 2);

// Itera na ordem: C=3, A=1, B=2
mapa.forEach((k, v) -> System.out.println(k + "=" + v));
```

### TreeMap

Chaves **ordenadas**.

```java
Map<String, Integer> mapa = new TreeMap<>();
mapa.put("C", 3);
mapa.put("A", 1);
mapa.put("B", 2);

// Chaves ordenadas: A, B, C
mapa.forEach((k, v) -> System.out.println(k + "=" + v));

// Navegação (igual TreeSet)
mapa.firstKey();    // "A"
mapa.lastKey();     // "C"
mapa.lowerKey("C"); // "B"
```

### Métodos Úteis (Java 8+)

```java
Map<String, Integer> mapa = new HashMap<>();

// putIfAbsent (só coloca se não existe)
mapa.putIfAbsent("Ana", 25);

// compute (calcula novo valor)
mapa.compute("Ana", (k, v) -> v == null ? 1 : v + 1);

// computeIfAbsent
mapa.computeIfAbsent("Bob", k -> 0);

// merge
mapa.merge("Ana", 1, Integer::sum);  // Soma 1 ao existente, ou põe 1

// replace
mapa.replace("Ana", 26);  // Só substitui se existe
mapa.replace("Ana", 25, 26);  // Só substitui se valor atual == 25

// getOrDefault
int idade = mapa.getOrDefault("João", 0);  // 0 se não existe

// putAll
Map<String, Integer> outro = Map.of("Carol", 30);
mapa.putAll(outro);
```

### Map.of() - Mapas Imutáveis (Java 9+)

```java
// Até 10 pares
Map<String, Integer> mapa = Map.of(
    "Ana", 25,
    "Bob", 30
);

// Com entries
Map<String, Integer> mapa2 = Map.ofEntries(
    Map.entry("Ana", 25),
    Map.entry("Bob", 30),
    Map.entry("Carol", 28)
);
```

### Java 21 - SequencedMap

```java
LinkedHashMap<String, Integer> mapa = new LinkedHashMap<>();
mapa.put("A", 1);
mapa.put("B", 2);
mapa.put("C", 3);

// Novos métodos
mapa.firstEntry();    // A=1
mapa.lastEntry();     // C=3
mapa.pollFirstEntry(); // Remove e retorna A=1
mapa.pollLastEntry();  // Remove e retorna C=3
mapa.reversed();       // Vista reversa
```

## 🎯 Quando Usar

| Tipo | Ordenação | Null | Performance |
|------|-----------|------|-------------|
| `HashSet` | ❌ | ✅ | O(1) |
| `LinkedHashSet` | Inserção | ✅ | O(1) |
| `TreeSet` | Natural/Comparator | ❌ | O(log n) |
| `HashMap` | ❌ | ✅ (1 key) | O(1) |
| `LinkedHashMap` | Inserção | ✅ | O(1) |
| `TreeMap` | Natural/Comparator | ❌ | O(log n) |

## 🎯 Boas Práticas

- Use interface (`List`, `Set`, `Map`) no tipo, não implementação
- `HashMap` para uso geral
- `LinkedHashMap` quando precisar de ordem
- `TreeMap/TreeSet` quando precisar de ordenação
- Use `Map.of()` para mapas pequenos imutáveis
- Override `equals()` e `hashCode()` para chaves customizadas
- Use `compute`, `merge` ao invés de get-then-put

## 🔗 Relacionado

- [[Interface Collection e List]]
- [[Generics]]
- [[Stream API]]
