---
aliases:
  - "Comparable e Comparator"
---
# Comparable e Comparator

> [[Collections e Generics MOC]] | [[Interface Collection e List]]

## 📖 Ordenação em Java

Java oferece duas formas de definir ordenação: `Comparable` e `Comparator`.

## 📋 Comparable

Define **ordem natural** da classe (ela sabe se comparar).

```java
public class Produto implements Comparable<Produto> {
    private String nome;
    private double preco;
    private int codigo;
    
    @Override
    public int compareTo(Produto outro) {
        // Negativo: this < outro
        // Zero: this == outro
        // Positivo: this > outro
        return Double.compare(this.preco, outro.preco);
    }
}

// Uso
List<Produto> produtos = new ArrayList<>();
// ... adicionar produtos

// Ordena pela ordem natural (preço)
Collections.sort(produtos);
produtos.sort(null);  // Mesma coisa

// Arrays também
Produto[] array = ...;
Arrays.sort(array);
```

### compareTo() Manual

```java
// Para números
return Integer.compare(this.id, outro.id);
return Long.compare(this.valor, outro.valor);
return Double.compare(this.preco, outro.preco);

// Para strings
return this.nome.compareTo(outro.nome);

// Múltiplos critérios
public int compareTo(Produto outro) {
    int cmp = this.categoria.compareTo(outro.categoria);
    if (cmp != 0) return cmp;
    
    cmp = Double.compare(this.preco, outro.preco);
    if (cmp != 0) return cmp;
    
    return Integer.compare(this.codigo, outro.codigo);
}

// Com Comparator (mais limpo)
public int compareTo(Produto outro) {
    return Comparator.comparing(Produto::getCategoria)
        .thenComparingDouble(Produto::getPreco)
        .thenComparingInt(Produto::getCodigo)
        .compare(this, outro);
}
```

## 🔀 Comparator

Define ordenação **externa** (alguém de fora compara).

```java
public class Produto {
    private String nome;
    private double preco;
    private int codigo;
    // getters...
}

// Comparators externos
Comparator<Produto> porPreco = Comparator.comparingDouble(Produto::getPreco);
Comparator<Produto> porNome = Comparator.comparing(Produto::getNome);
Comparator<Produto> porCodigo = Comparator.comparingInt(Produto::getCodigo);

// Uso
List<Produto> produtos = ...;

produtos.sort(porPreco);
produtos.sort(porNome);
Collections.sort(produtos, porCodigo);
```

### Comparator Factory Methods

```java
// Factory methods
Comparator<Produto> porPreco = Comparator.comparingDouble(Produto::getPreco);
Comparator<Produto> porNome = Comparator.comparing(Produto::getNome);
Comparator<Produto> porCodigo = Comparator.comparingInt(Produto::getCodigo);
Comparator<Produto> porData = Comparator.comparingLong(Produto::getTimestamp);

// Reverso
Comparator<Produto> precoReverso = porPreco.reversed();

// Encadeamento
Comparator<Produto> complexo = Comparator.comparing(Produto::getCategoria)
    .thenComparingDouble(Produto::getPreco)
    .thenComparing(Produto::getNome);

// Null handling
Comparator<Produto> nullsFirst = Comparator.nullsFirst(
    Comparator.comparing(Produto::getNome)
);
Comparator<Produto> nullsLast = Comparator.nullsLast(
    Comparator.comparing(Produto::getNome)
);

// Natural order (para tipos que implementam Comparable)
Comparator<String> natural = Comparator.naturalOrder();
Comparator<String> reverso = Comparator.reverseOrder();
```

### Lambda como Comparator

```java
// Lambda
produtos.sort((p1, p2) -> Double.compare(p1.getPreco(), p2.getPreco()));

// Method reference
produtos.sort(Comparator.comparingDouble(Produto::getPreco));

// Inline
produtos.sort(Comparator.comparing(Produto::getNome));
```

## 📊 Comparação

| Aspecto | Comparable | Comparator |
|---------|------------|------------|
| Localização | Dentro da classe | Externo |
| Métodos | `compareTo()` | `compare()` |
| Ordenações | Uma (natural) | Múltiplas |
| Flexibilidade | Baixa | Alta |
| Modifica classe | Sim | Não |

### Quando usar

**Comparable:**
- Ordem natural óbvia
- Você controla a classe
- Uma única forma de ordenar

**Comparator:**
- Múltiplas ordenações
- Classe de terceiros
- Ordenação contextual

## 🎭 Exemplos Práticos

### Ordenação Composta

```java
List<Pessoa> pessoas = ...;

// Por cidade, depois idade, depois nome
Comparator<Pessoa> comparator = Comparator
    .comparing(Pessoa::getCidade)
    .thenComparingInt(Pessoa::getIdade)
    .thenComparing(Pessoa::getNome);

pessoas.sort(comparator);
```

### Ordenação com Stream

```java
List<Produto> ordenados = produtos.stream()
    .filter(p -> p.getPreco() < 100)
    .sorted(Comparator.comparingDouble(Produto::getPreco).reversed())
    .limit(10)
    .toList();
```

### Ordenação Reversa

```java
// Reverso
List<Integer> numeros = new ArrayList<>(List.of(3, 1, 4, 1, 5));
numeros.sort(Comparator.reverseOrder());  // [5, 4, 3, 1, 1]

// Com Stream
List<Integer> reverso = numeros.stream()
    .sorted(Comparator.reverseOrder())
    .toList();
```

### TreeSet e TreeMap com Comparator

```java
// TreeSet customizado
Set<Produto> set = new TreeSet<>(
    Comparator.comparingDouble(Produto::getPreco)
);

// TreeMap com ordenação reversa
Map<String, Integer> mapa = new TreeMap<>(Comparator.reverseOrder());
mapa.put("C", 3);
mapa.put("A", 1);
mapa.put("B", 2);
// Ordem: C, B, A
```

## 🎯 Boas Práticas

- Implemente `Comparable` se houver ordem natural óbvia
- Use `Comparator` para ordenações contextuais
- Prefira `Comparator.comparing*` a lambdas manuais
- Use `Double.compare()` ao invés de `doubleValue - outra` (evita overflow)
- Encadeie comparators para ordenação composta
- Considere nulls com `nullsFirst()` ou `nullsLast()`
- Mantenha `compareTo()` consistente com `equals()`

## 🔗 Relacionado

- [[Interface Collection e List]]
- [[Set e Map]]
- [[Stream API]]
