---
aliases:
  - "Optional"
---
# Optional

> [[APIs Essenciais MOC]] | [[Exception Handling]]

## 📖 O que é Optional?

`Optional<T>` é um container que **pode ou não** conter um valor não-nulo. Força o tratamento de ausências.

```java
// Antes (NullPointerException risk)
Pessoa pessoa = buscarPessoa(id);
if (pessoa != null) {
    System.out.println(pessoa.getNome());
}

// Depois (explícito)
Optional<Pessoa> opt = buscarPessoa(id);
opt.ifPresent(p -> System.out.println(p.getNome()));
```

## 🏗️ Criando Optional

```java
// Vazio
Optional<String> vazio = Optional.empty();

// De valor (lança NPE se null)
Optional<String> comValor = Optional.of("texto");

// De valor ou vazio (mais comum)
Optional<String> opt = Optional.ofNullable(valor);
```

## 📋 Métodos de Acesso

### get() (evite)

```java
String valor = opt.get();  // Lança NoSuchElementException se vazio
// Só use se tiver certeza absoluta
```

### orElse (preferido)

```java
// Valor padrão
String resultado = opt.orElse("padrão");

// Criar valor dinamicamente (lazy)
String resultado = opt.orElseGet(() -> gerarValor());

// Lançar exceção
Pessoa pessoa = opt.orElseThrow();  // NoSuchElementException
Pessoa pessoa = opt.orElseThrow(() -> new RuntimeException("Não encontrado"));
Pessoa pessoa = opt.orElseThrow(() -> new NotFoundException(id));
```

### ifPresent / ifPresentOrElse

```java
// Executar se presente
opt.ifPresent(valor -> System.out.println(valor));
opt.ifPresent(System.out::println);

// Com else
opt.ifPresentOrElse(
    valor -> System.out.println("Encontrado: " + valor),
    () -> System.out.println("Não encontrado")
);
```

## 🔗 Encadeamento

### map

```java
Optional<String> nome = pessoa.map(Pessoa::getNome);
Optional<Integer> tamanho = pessoa.map(Pessoa::getNome)
    .map(String::length);

// Só executa se presente em cada etapa
```

### flatMap

```java
// Quando método já retorna Optional
Optional<Endereco> endereco = pessoa.flatMap(Pessoa::getEndereco);
Optional<String> cidade = pessoa.flatMap(Pessoa::getEndereco)
    .flatMap(Endereco::getCidade);
```

### filter

```java
Optional<Pessoa> adulto = pessoa.filter(p -> p.getIdade() >= 18);
Optional<String> nome = pessoa
    .filter(p -> p.isAtivo())
    .map(Pessoa::getNome);
```

## ⚖️ Verificação

```java
opt.isPresent();   // true se tem valor
opt.isEmpty();     // true se vazio (Java 11+)

// Uso
if (opt.isPresent()) {
    System.out.println(opt.get());
}

// Preferir ao invés de if:
opt.ifPresent(System.out::println);
```

## 📊 Exemplos Práticos

### Repository Pattern

```java
public Optional<Pessoa> buscarPorId(Long id) {
    return Optional.ofNullable(database.get(id));
}

// Uso
Optional<Pessoa> opt = repository.buscarPorId(1L);
Pessoa pessoa = opt.orElseThrow(() -> new NotFoundException(id));

// Ou
Pessoa pessoa = repository.buscarPorId(id)
    .orElseGet(() -> criarPessoaPadrao());
```

### Encadeamento Completo

```java
String resultado = repository.buscarPorId(id)
    .filter(p -> p.isAtivo())
    .map(Pessoa::getEndereco)
    .flatMap(Endereco::getCidade)
    .map(String::toUpperCase)
    .orElse("CIDADE DESCONHECIDA");
```

### Stream com Optional

```java
// FindFirst retorna Optional
Optional<Pessoa> primeiro = pessoas.stream()
    .filter(p -> p.getCidade().equals("SP"))
    .findFirst();

// Max/Min
Optional<Pessoa> maisVelho = pessoas.stream()
    .max(Comparator.comparing(Pessoa::getIdade));

Optional<Pessoa> maisNovo = pessoas.stream()
    .min(Comparator.comparing(Pessoa::getIdade));

// Reduce
Optional<Integer> soma = numeros.stream()
    .reduce(Integer::sum);
```

### Optional de Primitive Types

```java
OptionalInt maxInt = IntStream.of(1, 2, 3).max();
OptionalLong sumLong = LongStream.range(1, 100).sum();
OptionalDouble avg = DoubleStream.of(1.5, 2.5).average();

// Acesso
int valor = maxInt.orElse(0);
```

## ⚠️ Quando NÃO Usar

```java
// ❌ Não use como parâmetro
public void processar(Optional<Pessoa> pessoa) { }

// ✅ Use overloading
public void processar(Pessoa pessoa) { }
public void processar() { }

// ❌ Não use em campos
private Optional<String> nome;

// ✅ Use nullable
private String nome;

// ❌ Não use para forçar null check desnecessário
Optional<String> nome = Optional.of("João");  // Desnecessário
```

## 🆚 Optional vs Null

| Aspecto | Null | Optional |
|---------|------|----------|
| Explícito | ❌ | ✅ |
| Composição | ❌ | ✅ |
| Força tratamento | ❌ | ✅ |
| Overhead | Zero | Pequeno |
| Primitive types | ✅ | Usa especialização |

## 🎯 Boas Práticas

- Use `orElseThrow()` para casos de erro
- Use `orElseGet()` para valor dinâmico lazy
- Prefira `map/flatMap` a `ifPresent` encadeado
- Não use como parâmetro ou campo
- Não use `get()` sem `isPresent()`
- Use `isEmpty()` (Java 11+) ao invés de `!isPresent()`
- Optional é para **retornos**, não para estado interno

## 🔗 Relacionado

- [[Exception Handling]]
- [[APIs Essenciais MOC]]
- [[Stream API]]
