# Collections e Generics

> [[00 - Java MOC]] | [[00 - Orientação a Objetos MOC]] | [[00 - APIs Essenciais MOC]]

Guia completo de Collections Framework e Generics em Java.

## 📚 Tópicos

1. [[01 - Interface Collection e List]]
2. [[02 - Set e Map]]
3. [[03 - Generics]]
4. [[04 - Stream API]]
5. [[05 - Comparable e Comparator]]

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
- Java 21 adicionou [[06 - Outras Features 17-21]]

## 🔗 Relacionado

- [[01 - Interface Collection e List]]
- [[02 - Set e Map]]
- [[03 - Generics]]
- [[04 - Stream API]]
