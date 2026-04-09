---
aliases:
  - "Generics"
---
# Generics

> [[Collections e Generics MOC]] | [[Interface Collection e List]]

## 📖 O que são Generics?

Generics permitem **type safety** em tempo de compilação, parametrizando tipos.

```java
// Sem generics (Java 1.4-)
Lista lista = new Lista();
lista.adicionar("texto");
String s = (String) lista.get(0);  // Casting perigoso!

// Com generics (Java 5+)
Lista<String> lista = new Lista<>();
lista.adicionar("texto");
String s = lista.get(0);  // Sem casting, type-safe!
// lista.adicionar(123);  // ERRO de compilação
```

## 🏗️ Classes Genéricas

```java
public class Caixa<T> {
    private T conteudo;
    
    public void guardar(T item) {
        this.conteudo = item;
    }
    
    public T pegar() {
        return conteudo;
    }
}

// Uso
Caixa<String> caixaTexto = new Caixa<>();
caixaTexto.guardar("Hello");
String texto = caixaTexto.pegar();

Caixa<Integer> caixaNumero = new Caixa<>();
caixaNumero.guardar(42);
Integer numero = caixaNumero.pegar();
```

### Múltiplos Parâmetros

```java
public class Par<K, V> {
    private K chave;
    private V valor;
    
    public Par(K chave, V valor) {
        this.chave = chave;
        this.valor = valor;
    }
    
    public K getChave() { return chave; }
    public V getValor() { return valor; }
}

// Uso
Par<String, Integer> par = new Par<>("idade", 25);
```

## 📋 Métodos Genéricos

```java
public class Util {
    // <T> antes do tipo de retorno
    public static <T> T pegarPrimeiro(List<T> lista) {
        if (lista.isEmpty()) {
            throw new NoSuchElementException();
        }
        return lista.get(0);
    }
    
    // Múltiplos tipos
    public static <T, U> void processar(T item1, U item2) {
        System.out.println(item1 + " - " + item2);
    }
}

// Uso
String primeiro = Util.pegarPrimeiro(List.of("A", "B", "C"));
Util.<String>pegarPrimeiro(lista);  // Tipo explícito (raro)
```

## 🔒 Bounded Type Parameters

Restringe os tipos permitidos.

```java
// T deve ser Number ou subclasse
public class Calculadora<T extends Number> {
    public double somar(T a, T b) {
        return a.doubleValue() + b.doubleValue();
    }
}

// T deve implementar Comparable
public <T extends Comparable<T>> T maximo(List<T> lista) {
    return lista.stream().max(Comparator.naturalOrder()).orElse(null);
}

// Múltiplas bounds (classe + interfaces)
public class Classe<T extends Number & Comparable<T>> { }
```

### Wildcards (?)

```java
// Upper bounded (? extends)
// Aceita Number ou subclasse (Integer, Double...)
public double soma(List<? extends Number> numeros) {
    return numeros.stream()
        .mapToDouble(Number::doubleValue)
        .sum();
}

// Lower bounded (? super)
// Aceita Integer ou superclasse (Number, Object)
public void adicionar(List<? super Integer> lista) {
    lista.add(10);
}

// Unbounded (?)
// Aceita qualquer tipo
public void imprimir(List<?> lista) {
    for (Object item : lista) {
        System.out.println(item);
    }
}
```

### PEVS - Producer Extends, Consumer Super

```java
// Producer: você LÊ da coleção (extends)
List<? extends Number> numeros = List.of(1, 2, 3);
Number n = numeros.get(0);  // OK: pode ler
// numeros.add(4);          // ERRO: não sabe tipo exato

// Consumer: você ESCREVE na coleção (super)
List<? super Integer> ints = new ArrayList<Number>();
ints.add(42);               // OK: Integer cabe em Number
// Object o = ints.get(0);  // Só retorna Object
```

## 🏭 Type Erasure

Generics **só existem em compile time**. Em runtime, viram raw types.

```java
// Compile time
List<String> strings = new ArrayList<>();
List<Integer> integers = new ArrayList<>();

// Runtime (erasure)
// strings → List
// integers → List

// Consequências
// instanceof não funciona com tipos genéricos
// if (lista instanceof List<String>)  // ERRO

// Não pode criar array de tipo genérico
// T[] array = new T[10];  // ERRO

// Static fields não podem usar tipo da classe
public class Caixa<T> {
    // private static T campo;  // ERRO
}
```

## ⚠️ Limitações

```java
// ❌ Não pode instanciar tipo genérico
public <T> T criar() {
    return new T();  // ERRO
}

// ❌ Não pode array de genérico
List<String>[] array = new List<String>[10];  // ERRO

// ❌ Não pode catch de tipo genérico
// catch (T e) { }  // ERRO

// ✅ Workaround com Class<T>
public <T> T criar(Class<T> clazz) throws Exception {
    return clazz.getDeclaredConstructor().newInstance();
}

// ✅ Array de wildcard
List<?>[] array = new List<?>[10];  // OK
```

## 📊 Generics na API de Collections

```java
// Listas tipadas
List<String> lista = new ArrayList<>();
Map<String, Integer> mapa = new HashMap<>();
Set<Double> set = new HashSet<>();

// Métodos genéricos da API
List.<String>of("A", "B");
Collections.<Integer>emptyList();

// Streams
List<String> nomes = pessoas.stream()
    .map(Pessoa::getNome)
    .toList();
```

## 🎯 Boas Práticas

- Use generics sempre que possível
- Diamond operator `<>` para inferência
- `extends` para producers, `super` para consumers
- Prefira tipos genéricos a raw types
- Use bounded wildcards para APIs flexíveis
- Documente restrições de tipo
- Evite suppress warnings desnecessários

## 🔗 Relacionado

- [[Interface Collection e List]]
- [[Set e Map]]
- [[Java Avançado - Reflection]]
