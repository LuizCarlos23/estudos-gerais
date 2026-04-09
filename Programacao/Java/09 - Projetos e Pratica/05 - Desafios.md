---
aliases:
  - "Desafios"
---
# Desafios

> [[Projetos e Prática MOC]] | [[Mini-Projetos]]

## 🏆 Desafios de Código

Desafios para testar habilidades e criatividade.

## ⚡ Desafios Rápidos (1-2 horas)

### 1. One-Liners

```java
// Resolva em uma linha de Stream

// 1. Soma dos quadrados de números pares
List<Integer> numeros = List.of(1, 2, 3, 4, 5, 6);
// Resultado: 4 + 16 + 36 = 56

// 2. Encontrar string mais longa
List<String> palavras = List.of("Java", "Programação", "Code", "Desenvolvimento");

// 3. Contar ocorrências de cada char
String texto = "hello world";

// 4. Achatar lista de listas
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4), List.of(5));

// 5. Converter lista de strings para map (length -> string)
List<String> nomes = List.of("Ana", "Bob", "Carol", "Dave");

// Respostas
// 1. numeros.stream().filter(n -> n % 2 == 0).mapToInt(n -> n * n).sum();
// 2. palavras.stream().max(Comparator.comparingInt(String::length)).orElse("");
// 3. texto.chars().mapToObj(c -> (char) c).collect(Collectors.groupingBy(c -> c, Collectors.counting()));
// 4. nested.stream().flatMap(List::stream).toList();
// 5. nomes.stream().collect(Collectors.toMap(s -> s.length(), s -> s, (a, b) -> a));
```

### 2. Code Golf

```java
// Menor código possível

// 1. FizzBuzz em uma linha
// 2. Verificar palíndromo
// 3. Fibonacci recursivo
// 4. Inverter string
// 5. Contar vogais
```

### 3. Debug Challenge

```java
// Encontre o bug

// Bug 1: Comparação de strings
if (nome == "João") { }  // Deveria ser .equals()

// Bug 2: Modificação durante iteração
for (String item : lista) {
    if (item.startsWith("A")) lista.remove(item);
}  // ConcurrentModificationException

// Bug 3: Integer overflow
int max = Integer.MAX_VALUE;
int result = max + 1;  // Overflow!

// Bug 4: Thread safety
public class Contador {
    private int count;
    public void increment() { count++; }  // Não thread-safe
}

// Bug 5: Memory leak
static List<Object> cache = new ArrayList<>();
public void adicionar(Object obj) {
    cache.add(obj);  // Nunca remove!
}
```

## 🔥 Desafios de Design (1 dia)

### 4. Sistema de Cache

```
Implemente um cache com:
- TTL (time to live)
- Max size com LRU eviction
- Thread-safe
- Stats (hits, misses)
- Loading cache (carrega automaticamente)
```

### 5. Rate Limiter

```
Implemente um rate limiter:
- Token bucket algorithm
- Configurable rate
- Thread-safe
- Stats (requests allowed/denied)
```

### 6. Circuit Breaker

```
Implemente circuit breaker:
- Estados: closed, open, half-open
- Failure threshold
- Recovery timeout
- Stats
```

### 7. Retry Mechanism

```
Implemente retry com:
- Max retries
- Backoff exponencial
- Jitter
- Retryable exceptions
- Callback on retry
```

## 💀 Desafios Expert (1 semana)

### 8. Mini Framework Web

```
Crie um framework web com:
- Router (GET, POST, PUT, DELETE)
- Middleware pipeline
- Request/Response objects
- JSON serialization
- Template engine básico
- Static file serving
- Error handling
```

### 9. Database Connection Pool

```
Implemente connection pool com:
- Pool size configurável
- Connection validation
- Timeout
- Leak detection
- Stats
- Health check
```

### 10. Serialization Framework

```
Crie um serializer com:
- Annotation-based
- Suporte a JSON e XML
- Custom serializers
- Versioning
- Validation
```

### 11. Event Sourcing System

```
Implemente event sourcing:
- Event store
- Aggregate roots
- Projections
- Snapshotting
- Replay
```

### 12. Distributed Lock Manager

```
Implemente distributed lock:
- Reentrant locks
- Read/write locks
- Timeout
- Deadlock detection
- Fair/unfair modes
```

## 🎯 Competições

### Advent of Code

```
https://adventofcode.com/
- Desafios diários em dezembro
- Progressão de dificuldade
- Ranking global
```

### Codewars

```
https://www.codewars.com/
- Katas de código
- Sistema de ranks
- Comparar soluções
```

### LeetCode

```
https://leetcode.com/
- Problemas de interview
- Contests semanais
- Empresas reais
```

## 📝 Submissão

Para cada desafio completado:

1. Crie repositório Git
2. Adicione README com:
   - Descrição do problema
   - Como executar
   - Decisões de design
   - Possíveis melhorias
3. Adicione testes
4. Commit limpo e descritivo

## 🔗 Relacionado

- [[Mini-Projetos]]
- [[Exercícios Avançados]]
- [[Boas Práticas e Padrões MOC]]
