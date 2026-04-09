---
aliases:
  - "Stream API"
---
# Stream API

> [[Collections e Generics MOC]] | [[Java Avançado - Lambda e Functional Interfaces]]

## 📖 O que são Streams?

Streams permitem **processamento declarativo** de coleções com operações funcionais.

```java
// Sem Stream (imperativo)
List<String> nomesMaiusculos = new ArrayList<>();
for (Pessoa p : pessoas) {
    if (p.getIdade() >= 18) {
        nomesMaiusculos.add(p.getNome().toUpperCase());
    }
}
Collections.sort(nomesMaiusculos);

// Com Stream (declarativo)
List<String> nomes = pessoas.stream()
    .filter(p -> p.getIdade() >= 18)
    .map(p -> p.getNome().toUpperCase())
    .sorted()
    .toList();
```

## 🔄 Pipeline de Stream

```
Source → Intermediate Operations → Terminal Operation
 (lazy)                           (eager, executa pipeline)
```

### Características

- **Lazy**: Operações intermediárias só executam quando há terminal
- **Single-use**: Stream só pode ser consumida uma vez
- **Não modifica** a coleção original

## 🏗️ Criando Streams

```java
// De coleção
Stream<String> s1 = lista.stream();
Stream<String> s2 = lista.parallelStream();

// De array
Stream<Integer> s3 = Arrays.stream(new Integer[]{1, 2, 3});
IntStream s4 = Arrays.stream(new int[]{1, 2, 3});

// De valores
Stream<String> s5 = Stream.of("A", "B", "C");

// Vazio
Stream<Object> s6 = Stream.empty();

// Builder
Stream<String> s7 = Stream.<String>builder()
    .add("A")
    .add("B")
    .build();

// Iterate
Stream<Integer> s8 = Stream.iterate(0, n -> n + 2).limit(5);  // 0, 2, 4, 6, 8

// Generate
Stream<Double> s9 = Stream.generate(Math::random).limit(5);

// Range (IntStream)
IntStream s10 = IntStream.range(1, 5);      // 1, 2, 3, 4
IntStream s11 = IntStream.rangeClosed(1, 5); // 1, 2, 3, 4, 5

// De arquivo
Stream<String> linhas = Files.lines(Path.of("arquivo.txt"));

// Concatenar
Stream<String> s12 = Stream.concat(s1, s2);
```

## ⚙️ Operações Intermediárias

Retornam nova Stream, são **lazy**.

### Filter

```java
List<Integer> pares = numeros.stream()
    .filter(n -> n % 2 == 0)
    .toList();
```

### Map

```java
// Transformar elementos
List<String> nomes = pessoas.stream()
    .map(Pessoa::getNome)
    .toList();

// FlatMap (achatar)
List<String> palavras = frases.stream()
    .flatMap(frase -> Arrays.stream(frase.split(" ")))
    .toList();
```

### Sorted

```java
// Ordem natural
List<String> ordenada = nomes.stream()
    .sorted()
    .toList();

// Custom comparator
List<Pessoa> ordenada = pessoas.stream()
    .sorted(Comparator.comparing(Pessoa::getIdade).reversed())
    .toList();
```

### Distinct

```java
List<Integer> unicos = numeros.stream()
    .distinct()
    .toList();
```

### Limit / Skip

```java
// Primeiros 5
List<Integer> primeiros = numeros.stream()
    .limit(5)
    .toList();

// Pular 5, pegar resto
List<Integer> resto = numeros.stream()
    .skip(5)
    .toList();

// Paginação
List<Pessoa> pagina2 = pessoas.stream()
    .skip(10)
    .limit(10)
    .toList();
```

### Peek (debug)

```java
numeros.stream()
    .filter(n -> n % 2 == 0)
    .peek(n -> System.out.println("Filtrado: " + n))
    .map(n -> n * 2)
    .peek(n -> System.out.println("Mapeado: " + n))
    .toList();
```

## 🎯 Operações Terminais

Executam o pipeline e retornam resultado.

### toList / toSet / toCollection

```java
List<String> lista = stream.toList();           // Java 16+ (imutável)
Set<String> set = stream.collect(Collectors.toSet());
LinkedHashSet<String> linked = stream.collect(
    Collectors.toCollection(LinkedHashSet::new));

// Map
Map<String, Integer> mapa = pessoas.stream()
    .collect(Collectors.toMap(
        Pessoa::getNome,
        Pessoa::getIdade
    ));

// Com grouping
Map<String, List<Pessoa>> porCidade = pessoas.stream()
    .collect(Collectors.groupingBy(Pessoa::getCidade));

Map<String, Long> contagem = pessoas.stream()
    .collect(Collectors.groupingBy(
        Pessoa::getCidade,
        Collectors.counting()
    ));
```

### forEach

```java
pessoas.stream()
    .filter(p -> p.getIdade() >= 18)
    .forEach(System.out::println);

// Parallel stream
pessoas.parallelStream()
    .forEach(System.out::println);  // Ordem indefinida
```

### Reduce

```java
// Soma
int soma = numeros.stream()
    .reduce(0, Integer::sum);

// Máximo
Optional<Integer> max = numeros.stream()
    .reduce(Integer::max);

// Concatenar
String junto = palavras.stream()
    .reduce("", (a, b) -> a + " " + b);

// Custom
Produto maisCaro = produtos.stream()
    .reduce((p1, p2) -> p1.getPreco() > p2.getPreco() ? p1 : p2)
    .orElse(null);
```

### Collect

```java
// Joining
String nomes = pessoas.stream()
    .map(Pessoa::getNome)
    .collect(Collectors.joining(", ", "[", "]"));
// Resultado: "[Ana, Bob, Carol]"

// Summarizing (estatísticas)
IntSummaryStatistics stats = pessoas.stream()
    .collect(Collectors.summarizingInt(Pessoa::getIdade));

stats.getCount();   // 10
stats.getSum();     // 350
stats.getMin();     // 18
stats.getMax();     // 65
stats.getAverage(); // 35.0

// Partitioning (true/false)
Map<Boolean, List<Pessoa>> porMaioridade = pessoas.stream()
    .collect(Collectors.partitioningBy(p -> p.getIdade() >= 18));

// Grouping + redução
Map<String, Double> mediaSalarial = funcionarios.stream()
    .collect(Collectors.groupingBy(
        Funcionario::getDepartamento,
        Collectors.averagingDouble(Funcionario::getSalario)
    ));
```

### Matching

```java
boolean todosMaiores = pessoas.stream()
    .allMatch(p -> p.getIdade() >= 18);

boolean algumMenor = pessoas.stream()
    .anyMatch(p -> p.getIdade() < 18);

boolean nenhumIdoso = pessoas.stream()
    .noneMatch(p -> p.getIdade() >= 80);
```

### Find

```java
Optional<Pessoa> primeiro = pessoas.stream()
    .filter(p -> p.getCidade().equals("SP"))
    .findFirst();

Optional<Pessoa> qualquer = pessoas.stream()
    .filter(p -> p.getIdade() >= 18)
    .findAny();  // Qualquer um (útil em parallel)
```

### Count

```java
long quantidade = pessoas.stream()
    .filter(p -> p.getIdade() >= 18)
    .count();
```

## 🔢 Primitive Streams

```java
// Criar
IntStream ints = IntStream.range(1, 100);
DoubleStream doubles = DoubleStream.of(1.1, 2.2);
LongStream longs = LongStream.iterate(0, n -> n + 2).limit(50);

// Operações
int soma = IntStream.of(1, 2, 3, 4).sum();
OptionalInt max = IntStream.of(1, 2, 3).max();
OptionalDouble media = DoubleStream.of(1.5, 2.5, 3.5).average();

// Converter
Stream<Integer> boxed = ints.boxed();
int[] array = IntStream.of(1, 2, 3).toArray();
```

## ⚡ Parallel Streams

```java
// Executa em múltiplas threads
long count = lista.parallelStream()
    .filter(item -> item.isValid())
    .count();

// Quando usar:
// ✅ Operações independentes
// ✅ Grande volume de dados
// ✅ CPU-bound
// ❌ Ordem importa
// ❌ Estado compartilhado
// ❌ I/O bound

// Controlar thread pool (avançado)
ForkJoinPool customPool = new ForkJoinPool(10);
long result = customPool.submit(() ->
    lista.parallelStream()
        .filter(this::processar)
        .count()
).get();
```

## 📝 Exemplos Práticos

### Encadeamento Completo

```java
List<String> resultado = produtos.stream()
    .filter(p -> p.getPreco() > 50)
    .sorted(Comparator.comparing(Produto::getPreco).reversed())
    .map(Produto::getNome)
    .map(String::toUpperCase)
    .distinct()
    .limit(10)
    .toList();
```

### Grouping Complexo

```java
// Por departamento, depois por cargo, média salarial
Map<String, Map<String, Double>> analise = funcionarios.stream()
    .collect(Collectors.groupingBy(
        Funcionario::getDepartamento,
        Collectors.groupingBy(
            Funcionario::getCargo,
            Collectors.averagingDouble(Funcionario::getSalario)
        )
    ));
```

## 🎯 Boas Práticas

- Prefira streams a loops explícitos para transformações
- Use method references quando possível
- Evite efeitos colaterais em streams (stateless)
- Parallel streams só quando benchmark justificar
- Use primitive streams para números
- Use `toList()` (Java 16+) ao invés de `collect(toList())`
- Mantenha operações legíveis e curtas

## 🔗 Relacionado

- [[Java Avançado - Lambda e Functional Interfaces]]
- [[Interface Collection e List]]
- [[Java Moderno 17-21]]
