---
aliases:
  - "Sealed Classes"
---
# Sealed Classes

> [[Java Moderno 17-21 MOC]] | [[Herança e Polimorfismo]]

## 📖 O que são Sealed Classes? (Java 17)

Sealed classes **restringem** quais classes podem estendê-las. Útil para hierarquias fechadas.

```java
// Define quem pode estender
public sealed class Animal 
    permits Cachorro, Gato, Passaro {
    public abstract String emitirSom();
}

// Cada subclasse deve ser final, sealed ou non-sealed
public final class Cachorro extends Animal {
    @Override
    public String emitirSom() {
        return "Au au!";
    }
}

public final class Gato extends Animal {
    @Override
    public String emitirSom() {
        return "Miau!";
    }
}

public non-sealed class Passaro extends Animal {
    @Override
    public String emitirSom() {
        return "Piu piu!";
    }
}

// Animal pássaro = new Animal();  // ERRO: sealed
Animal a = new Cachorro();  // OK
```

## 📊 Modificadores de Subclasses

| Modificador | Significado |
|-------------|-------------|
| `final` | Não pode ter subclasses |
| `sealed` | Pode ter subclasses, mas só as listadas |
| `non-sealed` | Aberta para extensões novamente |

## 🎯 Uso com Pattern Matching (Java 21)

Switch exaustivo sem `default`.

```java
String som(Animal animal) {
    return switch (animal) {
        case Cachorro c -> "Au au!";
        case Gato g -> "Miau!";
        case Passaro p -> "Piu piu!";
        // Não precisa de default!
        // Compiler sabe que cobriu todos
    };
}

// Se adicionar novo tipo, compiler avisa!
```

### Hierarquia Profunda

```java
public sealed interface Forma 
    permits Circulo, Quadrado, Triangulo {
    double area();
}

public record Circulo(double raio) implements Forma {
    public double area() { return Math.PI * raio * raio; }
}

public record Quadrado(double lado) implements Forma {
    public double area() { return lado * lado; }
}

public record Triangulo(double base, double altura) implements Forma {
    public double area() { return (base * altura) / 2; }
}

// Uso
double calcularArea(Forma forma) {
    return switch (forma) {
        case Circulo(var raio) -> Math.PI * raio * raio;
        case Quadrado(var lado) -> lado * lado;
        case Triangulo(var base, var altura) -> (base * altura) / 2;
    };
}
```

## 📋 Sealed Interfaces

```java
public sealed interface Resultado<T> 
    permits Sucesso, Erro {
}

public record Sucesso<T>(T dados) implements Resultado<T> { }

public record Erro<T>(String mensagem, Exception excecao) implements Resultado<T> { }

// Uso
Resultado<Usuario> resultado = buscarUsuario(id);

String msg = switch (resultado) {
    case Sucesso(var user) -> "Encontrado: " + user.nome();
    case Erro(var msg, var ex) -> "Erro: " + msg;
};
```

### Railway Oriented Programming

```java
// Either pattern
public sealed interface Either<L, R> {
    record Left<L, R>(L value) implements Either<L, R> { }
    record Right<L, R>(R value) implements Either<L, R> { }
}

// Uso
Either<String, Usuario> resultado = autenticar(email, senha);

String output = switch (resultado) {
    case Either.Left(var erro) -> "Falha: " + erro;
    case Either.Right(var user) -> "Bem-vindo, " + user.nome();
};
```

## 🔄 Enums vs Sealed Classes

```java
// Enum: dados simples
public enum DiaSemana {
    SEGUNDA, TERCA, QUARTA, QUINTA, SEXTA, SABADO, DOMINGO
}

// Sealed: comportamento complexo
public sealed interface Expr {
    int avaliar();
}

public record Numero(int valor) implements Expr {
    @Override
    public int avaliar() { return valor; }
}

public record Soma(Expr esq, Expr dir) implements Expr {
    @Override
    public int avaliar() {
        return esq.avaliar() + dir.avaliar();
    }
}

public record Multiplicacao(Expr esq, Expr dir) implements Expr {
    @Override
    public int avaliar() {
        return esq.avaliar() * dir.avaliar();
    }
}

// AST
Expr expr = new Soma(
    new Numero(10),
    new Multiplicacao(new Numero(3), new Numero(4))
);

int resultado = expr.avaliar();  // 10 + (3 * 4) = 22
```

## 🎯 Casos de Uso

### Estados de Pagamento

```java
public sealed interface PagamentoStatus { }

public record Pendente(LocalDateTime criadoEm) implements PagamentoStatus { }

public record Processando(String gatewayId) implements PagamentoStatus { }

public record Aprovado(String transacaoId, LocalDateTime aprovadoEm) implements PagamentoStatus { }

public record Recusado(String motivo, LocalDateTime recusadoEm) implements PagamentoStatus { }

public record Cancelado(LocalDateTime canceladoEm) implements PagamentoStatus { }

// Uso
String descricao(PagamentoStatus status) {
    return switch (status) {
        case Pendente(var data) -> "Criado em " + data;
        case Processando(var id) -> "Processando no gateway " + id;
        case Aprovado(var id, var data) -> "Aprovado: " + id;
        case Recusado(var motivo, var data) -> "Recusado: " + motivo;
        case Cancelado(var data) -> "Cancelado em " + data;
    };
}
```

### Sistema de Arquivos

```java
public sealed interface FileSystemNode 
    permits File, Directory {
    String nome();
    long tamanho();
}

public record File(String nome, long tamanho) implements FileSystemNode { }

public record Directory(String nome, List<FileSystemNode> filhos) implements FileSystemNode {
    @Override
    public long tamanho() {
        return filhos.stream().mapToLong(FileSystemNode::tamanho).sum();
    }
}

// Recursive pattern matching
long calcularTamanho(FileSystemNode node) {
    return switch (node) {
        case File(var nome, var tamanho) -> tamanho;
        case Directory(var nome, var filhos) -> 
            filhos.stream().mapToLong(this::calcularTamanho).sum();
    };
}
```

## ⚠️ Regras

- `sealed` exige `permits` ou subclasses no mesmo arquivo
- Subclasses devem estar no mesmo módulo/package (ou mesmo arquivo)
- Cada subclasse deve ser `final`, `sealed` ou `non-sealed`
- `permits` lista deve ser exaustiva
- Não pode sealed com construtor privado

## 🎯 Boas Práticas

- Use sealed para hierarquias fechadas
- Combine com records para data carriers
- Use pattern matching exaustivo no switch
- Prefira sealed a enums para comportamento complexo
- Documente a intenção da hierarquia
- Use non-sealed quando quiser permitir extensão futura
- Evite hierarquias muito profundas (>3 níveis)

## 🔗 Relacionado

- [[Herança e Polimorfismo]]
- [[Records]]
- [[Pattern Matching]]
