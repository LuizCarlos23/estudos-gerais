---
aliases:
  - "Interface Collection e List"
---
# Interface Collection e List

> [[Collections e Generics MOC]] | [[Set e Map]]

## 📖 Interface Collection

Raiz da hierarquia de coleções.

```java
Collection<String> colecao = new ArrayList<>();

// Operações básicas
colecao.add("A");              // Adiciona
colecao.addAll(List.of("B", "C")); // Adiciona vários
colecao.remove("A");           // Remove
colecao.removeAll(List.of("B"));   // Remove vários
colecao.clear();               // Limpa tudo

// Informações
colecao.size();                // Tamanho
colecao.isEmpty();             // Está vazia?
colecao.contains("A");         // Contém elemento?
colecao.containsAll(List.of("A", "B")); // Contém todos?

// Iteração
for (String item : colecao) {
    System.out.println(item);
}

// Java 8+
colecao.removeIf(s -> s.startsWith("X"));
colecao.forEach(System.out::println);
```

## 📋 List

Lista ordenada que permite **elementos duplicados**.

### ArrayList

Array dinâmico. **Acesso rápido**, inserção lenta no meio.

```java
List<String> lista = new ArrayList<>();

// Operações
lista.add("Ana");
lista.add("Bob");
lista.add(1, "Carol");  // Inserir na posição
lista.set(0, "Ana Maria");  // Substituir
String nome = lista.get(0);  // Acesso por índice
lista.remove(0);  // Remove por índice
lista.remove("Bob");  // Remove por objeto

// Informações
int tamanho = lista.size();
boolean vazio = lista.isEmpty();
boolean tem = lista.contains("Ana");
int posicao = lista.indexOf("Bob");  // -1 se não existe

// Iteração
for (int i = 0; i < lista.size(); i++) {
    System.out.println(lista.get(i));
}

for (String nome : lista) {
    System.out.println(nome);
}

lista.forEach(System.out::println);

// Java 8+
lista.removeIf(n -> n.startsWith("A"));
lista.replaceAll(String::toUpperCase);
lista.sort(String::compareTo);

// Java 21 - SequencedCollection
lista.addFirst("Primeiro");
lista.addLast("Último");
lista.getFirst();
lista.getLast();
lista.reversed();  // Vista reversa
```

### LinkedList

Lista duplamente encadeada. **Inserção/remoção rápida** no meio, acesso lento por índice.

```java
List<String> lista = new LinkedList<>();
lista.add("A");
lista.add("B");

// Funciona como deque também
Deque<String> deque = new LinkedList<>();
deque.addFirst("A");    // Push início
deque.addLast("C");     // Push fim
deque.removeFirst();    // Pop início
deque.removeLast();     // Pop fim
deque.peekFirst();      // Olhar início
deque.peekLast();       // Olhar fim
```

### List.of() - Listas Imutáveis (Java 9+)

```java
// Lista imutável (não pode modificar)
List<String> fixa = List.of("A", "B", "C");
// fixa.add("D");  // UnsupportedOperationException

// Vazia
List<String> vazia = List.of();
```

### Arrays.asList()

```java
// Lista de tamanho fixo (backed pelo array)
List<String> lista = Arrays.asList("A", "B", "C");
lista.set(0, "X");  // OK
// lista.add("D");  // UnsupportedOperationException
```

## 📊 Operações Comuns

### Copiar e Converter

```java
// Array → List
String[] array = {"A", "B", "C"};
List<String> lista = new ArrayList<>(Arrays.asList(array));

// List → Array
String[] arr = lista.toArray(new String[0]);

// Copiar lista
List<String> copia = new ArrayList<>(original);
List<String> copia2 = List.copyOf(original);  // Imutável
```

### Sublista

```java
List<Integer> numeros = List.of(0, 1, 2, 3, 4, 5, 6, 7, 8, 9);
List<Integer> parte = numeros.subList(2, 6);  // [2, 3, 4, 5]

// Modificar sublista reflete na original
parte.clear();  // Remove da original também
```

### Ordenação

```java
List<String> nomes = new ArrayList<>(List.of("Carol", "Ana", "Bob"));

// Sort in-place
nomes.sort(String::compareTo);
Collections.sort(nomes);

// Ordem reversa
nomes.sort(Comparator.reverseOrder());

// Customizada
nomes.sort(Comparator.comparing(String::length));
```

## 🎯 ArrayList vs LinkedList

| Operação | ArrayList | LinkedList |
|----------|-----------|------------|
| get(i) | O(1) | O(n) |
| add(e) | O(1) amortizado | O(1) |
| add(i, e) | O(n) | O(n) |
| remove(i) | O(n) | O(n) |
| Memória | Menor | Maior (nós) |

**Regra**: Use `ArrayList` na maioria dos casos. Só use `LinkedList` se benchmark provar necessidade.

## 🔗 Relacionado

- [[Set e Map]]
- [[Generics]]
- [[Stream API]]
