---
aliases:
  - Collections e Generics MOC
---
# Collections e Generics

> [[Java MOC]] | [[Orientação a Objetos MOC]] | [[APIs Essenciais]]

Guia completo de Collections Framework e Generics em Java.

## 📚 Tópicos

1. [[Interface Collection e List]]
2. [[Set e Map]]
3. [[Generics]]
4. [[Stream API]]
5. [[Comparable e Comparator]]

## 🏗️ Hierarquia

```
Iterable
  └─ Collection
       ├─ List (ordenada, permite duplicatas)
       │    ├─ ArrayList
       │    ├─ LinkedList
       │    └─ Vector (legacy)
       ├─ Set (sem duplicatas)
       │    ├─ HashSet
       │    ├─ LinkedHashSet
       │    └─ TreeSet
       └─ Queue (fila)
            ├─ PriorityQueue
            └─ ArrayDeque

Map (não é Collection, mas parte do framework)
  ├─ HashMap
  ├─ LinkedHashMap
  ├─ TreeMap
  └─ Hashtable (legacy)
```

## 🎯 Quando Usar

| Coleção | Quando Usar |
|---------|-------------|
| `ArrayList` | Acesso rápido, inserção no final |
| `LinkedList` | Muitas inserções/remoções no meio |
| `HashSet` | Elementos únicos, sem ordem |
| `LinkedHashSet` | Elementos únicos, ordem de inserção |
| `TreeSet` | Elementos únicos, ordenados |
| `HashMap` | Chave-valor, sem ordem |
| `LinkedHashMap` | Chave-valor, ordem de inserção |
| `TreeMap` | Chave-valor, chaves ordenadas |

## 🔗 Notas

- Generics garantem **type safety** em compile time
- Stream API permite operações **declarativas**
- Java 21 adicionou [[Sequenced Collections]]

## 🔗 Relacionado

- [[Interface Collection e List]]
- [[Set e Map]]
- [[Generics]]
- [[Stream API]]
