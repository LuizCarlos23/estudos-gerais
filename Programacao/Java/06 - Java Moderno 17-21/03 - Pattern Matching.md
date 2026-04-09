---
aliases:
  - "Pattern Matching"
---
# Pattern Matching

> [[Java Moderno 17-21 MOC]] | [[Operadores]]

## 📖 Pattern Matching

Pattern matching permite **extrair dados** de objetos enquanto verifica tipo.

## instanceof Pattern (Java 16)

```java
// Antes
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// Depois (Java 16)
if (obj instanceof String s) {
    System.out.println(s.length());  // s já declarado e cast feito
}

// Com condições (flow scoping)
if (obj instanceof String s && s.length() > 5) {
    System.out.println(s.toUpperCase());  // s só existe aqui
}

// Pattern não casa se condição falhar
if (!(obj instanceof String s)) {
    System.out.println("Não é string");
    // System.out.println(s);  // ERRO: s não existe aqui
}
```

### Flow Scoping

```java
// s definitivamente atribuído aqui
if (obj instanceof String s && s.length() > 5) {
    // s acessível
}

// s pode não estar atribuído
if (obj instanceof String s || s.length() > 5) {
    // ERRO: s pode não existir
}

// Pattern falha
if (obj instanceof String s) {
    // OK
} else {
    // System.out.println(s);  // ERRO: pode não ter casado
}

// Definitivamente atribuído
boolean isLongString = obj instanceof String s && s.length() > 100;
if (isLongString) {
    System.out.println(s);  // OK: só true se pattern casou
}
```

## Record Patterns (Java 21)

Destructuring de records.

```java
record Ponto(int x, int y) { }
record Circulo(Ponto centro, double raio) { }

// instanceof
if (obj instanceof Ponto(int x, int y)) {
    System.out.println(x + ", " + y);
}

// Nested
if (obj instanceof Circulo(Ponto(var x, var y), var raio)) {
    System.out.println("Centro: " + x + ", " + y + ", Raio: " + raio);
}
```

### Record Patterns em Switch

```java
String descreve(Object obj) {
    return switch (obj) {
        case String s -> "String: " + s;
        case Integer i -> "Inteiro: " + i;
        case Ponto(var x, var y) -> "Ponto(" + x + ", " + y + ")";
        case null -> "Nulo";
        default -> "Outro";
    };
}
```

## Var Patterns (Java 21)

```java
// var pattern casa com qualquer coisa
if (obj instanceof Ponto(var x, var y)) {
    // x e y inferidos como int
}

// Equivalente a:
if (obj instanceof Ponto(int x, int y)) { }

// Útil quando tipo é óbvio
for (var item : lista) { }

// Em switch
switch (obj) {
    case Ponto(var x, var y) -> ...
}
```

## Guarded Patterns (Java 17 preview, 21 padrão)

```java
// Condição no pattern
String classificar(Object obj) {
    return switch (obj) {
        case String s when s.isEmpty() -> "String vazia";
        case String s when s.length() < 10 -> "String curta";
        case String s -> "String longa: " + s;
        case Integer i when i > 100 -> "Inteiro grande";
        case Integer i -> "Inteiro pequeno: " + i;
        case null -> "Nulo";
        default -> "Outro tipo";
    };
}

// Com records
String descrevePonto(Object obj) {
    return switch (obj) {
        case Ponto(var x, var y) when x == 0 && y == 0 -> "Origem";
        case Ponto(var x, var y) when x == 0 -> "No eixo Y";
        case Ponto(var x, var y) when y == 0 -> "No eixo X";
        case Ponto(var x, var y) -> "Ponto genérico";
        default -> "Não é ponto";
    };
}
```

## 🎯 Padrão Exaustivo

Com sealed classes, não precisa de `default`.

```java
sealed interface Forma permits Circulo, Quadrado { }

record Circulo(double raio) implements Forma { }
record Quadrado(double lado) implements Forma { }

// Exaustivo (compiler verifica)
double area(Forma forma) {
    return switch (forma) {
        case Circulo(var raio) -> Math.PI * raio * raio;
        case Quadrado(var lado) -> lado * lado;
        // Sem default!
    };
}

// Se adicionar nova forma, compiler erro!
```

### null Handling

```java
// Sem null handling
switch (obj) {
    case String s -> s.length();
    case Integer i -> i;
    // NullPointerException se obj for null
}

// Com null
switch (obj) {
    case String s -> s.length();
    case Integer i -> i;
    case null -> 0;
    default -> -1;
}

// null primeiro (mais seguro)
switch (obj) {
    case null -> throw new NullPointerException();
    case String s -> s.length();
    default -> -1;
}
```

## 📊 Exemplos Práticos

### Parser de Expressões

```java
sealed interface Expr permits Numero, Soma, Subtracao { }
record Numero(int valor) implements Expr { }
record Soma(Expr esq, Expr dir) implements Expr { }
record Subtracao(Expr esq, Expr dir) implements Expr { }

// Avaliação recursiva
int avaliar(Expr expr) {
    return switch (expr) {
        case Numero(int n) -> n;
        case Soma(var esq, var dir) -> avaliar(esq) + avaliar(dir);
        case Subtracao(var esq, var dir) -> avaliar(esq) - avaliar(dir);
    };
}

// Uso
Expr expr = new Soma(
    new Numero(10),
    new Subtracao(new Numero(5), new Numero(2))
);
int resultado = avaliar(expr);  // 10 + (5 - 2) = 13
```

### Processamento de Eventos

```java
sealed interface Evento {
    LocalDateTime timestamp();
}

record Clique(String elemento, LocalDateTime timestamp) implements Evento { }
record TeclaDigitada(String tecla, LocalDateTime timestamp) implements Evento { }
record Scroll(int posicao, LocalDateTime timestamp) implements Evento { }
record Logout(LocalDateTime timestamp) implements Evento { }

// Log
String log(Evento evento) {
    return switch (evento) {
        case Clique(var elem, var ts) -> 
            "[%s] Clique em %s".formatted(ts, elem);
        case TeclaDigitada(var tecla, var ts) -> 
            "[%s] Tecla: %s".formatted(ts, tecla);
        case Scroll(var pos, var ts) -> 
            "[%s] Scroll: %dpx".formatted(ts, pos);
        case Logout(var ts) -> 
            "[%s] Logout".formatted(ts);
    };
}
```

## 🎯 Boas Práticas

- Use pattern matching para reduzir boilerplate
- Combine sealed + records + pattern matching
- Use guarded patterns para condições complexas
- Coloque `case null` explicitamente
- Aproveite exhaustividade do compiler
- Use `var` quando tipo é óbvio
- Evite patterns muito profundos (legibilidade)

## 🔗 Relacionado

- [[Records]]
- [[Sealed Classes]]
- [[Switch Patterns e Guards]]
