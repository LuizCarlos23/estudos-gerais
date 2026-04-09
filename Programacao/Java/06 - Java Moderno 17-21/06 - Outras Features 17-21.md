---
aliases:
  - "Outras Features 17-21"
---
# Outras Features 17-21

> [[Java Moderno 17-21 MOC]]

Features adicionais nas versões 17 a 21.

## 📖 Java 17 (LTS)

### Strong Encapsulation

```bash
# Bloqueia acesso reflexivo a APIs internas
java --illegal-access=deny MyApp

# Permitir específico
java --add-opens java.base/java.lang=ALL-UNNAMED
```

### Switch Pattern Matching (Preview)

```java
// Preview no 17, melhorado no 18-20, padrão no 21
Object obj = ...;
String s = switch (obj) {
    case String s -> s;
    case Integer i -> "Int: " + i;
    default -> "Outro";
};
```

### Deprecate Applet API

```java
// java.applet.* marcado para remoção
// Não usar mais
```

## 📖 Java 18

### UTF-8 por Padrão

```java
// Charset padrão agora é UTF-8
new FileReader("arquivo.txt");  // UTF-8
new FileWriter("saida.txt");    // UTF-8

// Propriedade para compatibilidade
-Dnative.encoding
```

### Code Snippets no JavaDoc

```java
/**
 * Exemplo de uso:
 * {@snippet :
 * List<String> lista = List.of("A", "B");
 * lista.forEach(System.out::println);
 * }
 */
```

### Simple Web Server (JDK Tool)

```bash
# Servidor estático
jwebserver -p 8080 -d .

# API
import com.sun.net.httpserver.*;
```

### @Snippet JavaDoc

```java
/**
 * {@snippet class="exemplo.ExemploCodigo" region="uso"}
 */
```

## 📖 Java 19

### Virtual Threads (Preview)

```java
// Preview inicial
Thread.startVirtualThread(() -> {});
```

### Structured Concurrency (Incubator)

```java
// Gerencia grupo de threads como unidade
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var user = scope.fork(() -> buscarUsuario(id));
    var orders = scope.fork(() -> buscarPedidos(id));
    
    scope.join();
    scope.throwIfFailed();
    
    processar(user.resultNow(), orders.resultNow());
}
```

### Record Patterns (Preview)

```java
// Preview inicial
if (obj instanceof Point(int x, int y)) {
    System.out.println(x + ", " + y);
}
```

## 📖 Java 20

### Scoped Values (Incubator)

```java
static final ScopedValue<Usuario> USER = ScopedValue.newInstance();

ScopedValue.where(USER, usuario).run(() -> {
    // Código com contexto
});
```

### Record Patterns (Preview 2)

```java
// Melhorias no pattern matching
switch (obj) {
    case Point(var x, var y) -> ...
}
```

### Foreign Function & Memory API (Incubator)

```java
// Acesso seguro a código nativo
import java.lang.foreign.*;

// Substitui JNI com segurança
```

## 📖 Java 21 (LTS)

### Sequenced Collections

```java
// Interfaces novas
interface SequencedCollection<E> extends Collection<E> {
    void addFirst(E);
    void addLast(E);
    E getFirst();
    E getLast();
    E removeFirst();
    E removeLast();
    SequencedCollection<E> reversed();
}

// Implementações
List<String> lista = new ArrayList<>();
lista.addFirst("A");
lista.addLast("Z");
lista.getFirst();
lista.getLast();
lista.reversed();

// LinkedHashMap
LinkedHashMap<String, Integer> mapa = new LinkedHashMap<>();
mapa.firstEntry();
mapa.lastEntry();
mapa.pollFirstEntry();
mapa.pollLastEntry();
mapa.reversed();
```

### String Templates (Preview)

```java
// Interpolação (preview)
String nome = "João";
int idade = 25;

String msg = STR."Olá, \{nome}! Você tem \{idade} anos.";

// Multiline
String json = STR."""
    {
      "nome": "\{nome}",
      "idade": \{idade}
    }
    """;

// Processadores customizados
String sql = SQL."SELECT * FROM users WHERE id = \{id}";
Path path = FMT."./docs/\{nomeArquivo}";
```

### Unnamed Patterns e Variables (Preview)

```java
// Underscore para ignorar
if (obj instanceof Point(int x, _)) {
    // Só importa x
}

switch (obj) {
    case Point(_, _) -> "Qualquer ponto";
    case _ -> "Não é ponto";  // Default unnamed
}

// Lambda
(x, _) -> x;  // Ignora segundo parâmetro

// Try
try (var _) {
    // Recurso não precisa de nome
}
```

### Unnamed Classes (Preview)

```java
// Main sem classe
void main() {
    System.out.println("Hello!");
}

// Sem precisão de public class
class Programa {
    void main() { }
}
```

### Key Encapsulation Mechanism API

```java
// Nova API para KEMs
import javax.crypto.*;
```

### Vector API (Incubator 4)

```java
// SIMD operations
import jdk.incubator.vector.*;
```

## 🎯 Features para Production

### ZGC (Java 15+, melhorado 21)

```bash
# Garbage Collector de baixa latência
java -XX:+UseZGC MyApp

# Sub-millisecond pauses
java -XX:+UseZGC -XX:+ZGenerational MyApp
```

### Shenandoah GC

```bash
java -XX:+UseShenandoahGC MyApp
```

### CDS Archives

```bash
# Class Data Sharing
java -Xshare:dump
java -Xshare:on -jar app.jar
```

## 🎯 Boas Práticas

- Use Java 21 LTS para novos projetos
- Ative ZGC para baixa latência
- Use Virtual Threads para I/O
- Monitore pinning em produção
- Use ScopedValue ao invés de ThreadLocal
- Explore String Templates (quando padrão)
- Use Sequenced Collections para filas/deques

## 🔗 Relacionado

- [[Java Moderno 17-21 MOC]]
- [[Virtual Threads]]
- [[Concorrência e Performance]]
