---
aliases:
  - "Switch Patterns e Guards"
---
# Switch Patterns e Guards

> [[Java Moderno 17-21 MOC]] | [[Controle de Fluxo]]

## 📖 Switch Expression (Java 14)

Switch que **retorna valor**.

```java
// Tradicional
int numero = 3;
String dia;
switch (numero) {
    case 1:
        dia = "Domingo";
        break;
    case 2:
        dia = "Segunda";
        break;
    default:
        dia = "Outro";
}

// Expression (Java 14+)
String dia = switch (numero) {
    case 1 -> "Domingo";
    case 2 -> "Segunda";
    case 3 -> "Terça";
    default -> "Outro";
};
```

### Yield para Blocos

```java
String tipo = switch (dia) {
    case 1, 7 -> {
        System.out.println("Fim de semana");
        yield "Livre";
    }
    case 2, 3, 4, 5, 6 -> {
        System.out.println("Dia útil");
        yield "Trabalho";
    }
    default -> "Inválido";
};
```

## 🎯 Pattern Matching Switch (Java 21)

Switch baseado em **tipo**, não só valor.

```java
Object obj = getObject();

String resultado = switch (obj) {
    case Integer i -> "Inteiro: " + i;
    case Double d -> "Decimal: " + d;
    case String s -> "Texto: " + s;
    case Boolean b -> "Boolean: " + b;
    case null -> "Nulo";
    default -> "Outro tipo";
};
```

### Sem default com Sealed

```java
sealed interface Resultado { }
record Sucesso(String dados) implements Resultado { }
record Erro(String mensagem) implements Resultado { }

// Não precisa de default (exaustivo)
String output = switch (resultado) {
    case Sucesso(var dados) -> "OK: " + dados;
    case Erro(var msg) -> "ERRO: " + msg;
};
```

## 📝 Guarded Patterns (Java 21)

Condições dentro do case.

```java
String classificar(Object obj) {
    return switch (obj) {
        case Integer i when i > 100 -> "Inteiro grande";
        case Integer i when i > 0 -> "Inteiro positivo";
        case Integer i when i < 0 -> "Inteiro negativo";
        case Integer i -> "Zero";
        case String s when s.length() > 50 -> "Texto longo";
        case String s -> "Texto curto";
        case null -> "Nulo";
        default -> "Outro";
    };
}
```

### Ordenação dos Cases

```java
// ❌ ERRADO: cases específicos depois de genéricos
switch (obj) {
    case Number n -> "Número";      // Pega todos os números
    case Integer i -> "Inteiro";    // UNREACHABLE!
}

// ✅ CERTO: específico primeiro
switch (obj) {
    case Integer i when i > 0 -> "Positivo";
    case Integer i -> "Inteiro";
    case Number n -> "Número";
    default -> "Outro";
}
```

## 🔄 null Handling

```java
// null case explícito
String desc = switch (obj) {
    case null -> "Valor nulo";
    case String s -> "String: " + s;
    default -> "Outro";
};

// null com ação
String resultado = switch (obj) {
    case null, case "" -> "Vazio";
    case String s -> s.trim();
    default -> obj.toString();
};
```

## 📊 Exemplos Avançados

### AST Evaluation

```java
sealed interface Expr { }
record Num(int v) implements Expr { }
record Add(Expr a, Expr b) implements Expr { }
record Mul(Expr a, Expr b) implements Expr { }

int eval(Expr e) {
    return switch (e) {
        case Num(var v) -> v;
        case Add(var a, var b) -> eval(a) + eval(b);
        case Mul(var a, var b) -> eval(a) * eval(b);
    };
}

// Uso
Expr expr = new Add(new Num(10), new Mul(new Num(3), new Num(4)));
int resultado = eval(expr);  // 10 + (3 * 4) = 22
```

### JSON-like Processing

```java
sealed interface JsonValue { }
record JString(String value) implements JsonValue { }
record JNumber(double value) implements JsonValue { }
record JBoolean(boolean value) implements JsonValue { }
record JNull() implements JsonValue { }
record JArray(List<JsonValue> elements) implements JsonValue { }
record JObject(Map<String, JsonValue> properties) implements JsonValue { }

String print(JsonValue json) {
    return switch (json) {
        case JString(var s) -> "\"" + s + "\"";
        case JNumber(var n) -> String.valueOf(n);
        case JBoolean(var b) -> String.valueOf(b);
        case JNull j -> "null";
        case JArray(var elems) -> 
            "[" + elems.stream().map(this::print).collect(Collectors.joining(", ")) + "]";
        case JObject(var props) -> 
            "{" + props.entrySet().stream()
                .map(e -> "\"" + e.getKey() + "\": " + print(e.getValue()))
                .collect(Collectors.joining(", ")) + "}";
    };
}
```

### Command Pattern

```java
sealed interface Command { }
record Create(String nome, String email) implements Command { }
record Update(Long id, String nome) implements Command { }
record Delete(Long id) implements Command { }
record List(int pagina, int tamanho) implements Command { }

String processar(Command cmd) {
    return switch (cmd) {
        case Create(var nome, var email) -> 
            "Criar usuário %s (%s)".formatted(nome, email);
        case Update(var id, var nome) -> 
            "Atualizar %d: %s".formatted(id, nome);
        case Delete(var id) -> 
            "Deletar %d".formatted(id);
        case List(var pagina, var tamanho) -> 
            "Listar página %d (tamanho %d)".formatted(pagina, tamanho);
    };
}
```

## 🎯 Domínio Exaustivo

### Sistema de Arquivos

```java
sealed interface Node {
    String nome();
}
record Arquivo(String nome, long tamanho) implements Node { }
record Pasta(String nome, List<Node> filhos) implements Node { }
record Link(String nome, Node destino) implements Node { }

String detalhes(Node node) {
    return switch (node) {
        case Arquivo(var nome, var tamanho) -> 
            "📄 %s (%d bytes)".formatted(nome, tamanho);
        case Pasta(var nome, var filhos) -> 
            "📁 %s (%d itens)".formatted(nome, filhos.size());
        case Link(var nome, var destino) -> 
            "🔗 %s → %s".formatted(nome, destino.nome());
    };
}
```

## ⚠️ Pontos Importantes

### Dominance Check

```java
// ❌ ERRO: case genérico antes de específico
switch (obj) {
    case Object o -> "Object";     // Dominates all
    case String s -> "String";     // UNREACHABLE
}

// ✅ OK
switch (obj) {
    case String s -> "String";
    case Number n -> "Number";
    case Object o -> "Other";
}
```

### Refinamento de Tipo

```java
// Guard pode refinar
switch (obj) {
    case String s when s.isEmpty() -> "Vazio";
    case String s -> "Não vazio: " + s.length();
}

// Mas NÃO pode repetir tipo sem guard
switch (obj) {
    case String s -> "Primeiro";
    // case String s -> "Segundo";  // ERRO: duplicado
}
```

## 🎯 Boas Práticas

- Use switch expression ao invés de statement
- Combine com sealed para exhaustividade
- Coloque cases específicos primeiro
- Use `case null` explicitamente
- Prefira guards a nested switches
- Mantenha cases curtos (extrai métodos se longo)
- Use `yield` para lógica complexa no bloco
- Documente quando `default` é intencional

## 🔗 Relacionado

- [[Pattern Matching]]
- [[Controle de Fluxo]]
- [[Sealed Classes]]
