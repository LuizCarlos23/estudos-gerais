---
aliases:
  - "Records"
---
# Records

> [[Java Moderno 17-21 MOC]] | [[Classes e Objetos]]

## 📖 O que são Records? (Java 16+, padrão no 17+)

Records são classes imutáveis focadas em **dados**. Geram automaticamente: construtor, getters, `equals()`, `hashCode()`, `toString()`.

```java
// Declaração
public record Pessoa(String nome, int idade) { }

// Uso
Pessoa p = new Pessoa("João", 25);
p.nome();       // Getter (não getNome!)
p.idade();
System.out.println(p);  // Pessoa[nome=João, idade=25]
p.equals(new Pessoa("João", 25));  // true
```

## 🏗️ O que o Record gera

```java
// Record
public record Ponto(int x, int y) { }

// Equivalente aproximado
public final class Ponto {
    private final int x;
    private final int y;
    
    public Ponto(int x, int y) {
        this.x = x;
        this.y = y;
    }
    
    public int x() { return x; }
    public int y() { return y; }
    
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o instanceof Ponto p) {
            return x == p.x && y == p.y;
        }
        return false;
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }
    
    @Override
    public String toString() {
        return "Ponto[x=" + x + ", y=" + y + "]";
    }
}
```

## 🔧 Customização

### Construtor Compacto

```java
public record Usuario(String email, String senha) {
    // Construtor compacto (validação)
    public Usuario {
        if (email == null || email.isEmpty()) {
            throw new IllegalArgumentException("Email obrigatório");
        }
        if (senha.length() < 6) {
            throw new IllegalArgumentException("Senha muito curta");
        }
        // Não precisa: this.email = email; (implícito)
    }
}
```

### Construtor Normal

```java
public record Produto(String nome, double preco) {
    // Construtor alternativo
    public Produto(String nome) {
        this(nome, 0.0);  // Deve delegar ao canônico
    }
    
    public Produto {
        if (preco < 0) {
            preco = 0;  // Pode modificar parâmetro antes de atribuir
        }
    }
}
```

### Métodos

```java
public record Circulo(double raio) {
    // Método estático (factory)
    public static Circulo deDiametro(double diametro) {
        return new Circulo(diametro / 2);
    }
    
    // Método de instância
    public double area() {
        return Math.PI * raio * raio;
    }
    
    public double perimetro() {
        return 2 * Math.PI * raio;
    }
}

// Uso
Circulo c = new Circulo(5);
c.area();     // 78.54
c.perimetro(); // 31.42

Circulo c2 = Circulo.deDiametro(10);
```

### Campos Estáticos e Métodos

```java
public record Config(String host, int porta) {
    // Campo estático
    private static final int MAX_PORTA = 65535;
    
    // Método estático
    public static Config localhost() {
        return new Config("localhost", 8080);
    }
    
    // Método estático
    public static Config fromUrl(String url) {
        // parsing
        return new Config(host, porta);
    }
}
```

## 📊 Record com Interfaces

```java
public interface Desenhavel {
    void desenhar();
}

public record Circulo(double raio) implements Desenhavel {
    @Override
    public void desenhar() {
        System.out.println("Desenhando círculo de raio " + raio);
    }
}
```

## 🔄 Record Patterns (Java 21)

Destructuring em pattern matching.

```java
record Ponto(int x, int y) { }

// instanceof
if (obj instanceof Ponto(int x, int y)) {
    System.out.println(x + ", " + y);
}

// Switch
String desc = switch (obj) {
    case Ponto(int x, int y) when x == 0 && y == 0 -> "Origem";
    case Ponto(int x, int y) when x == 0 -> "Eixo Y";
    case Ponto(int x, int y) when y == 0 -> "Eixo X";
    case Ponto p -> "Ponto(" + p.x() + ", " + p.y() + ")";
    default -> "Não é ponto";
};

// Var pattern (Java 21)
if (obj instanceof Ponto(var x, var y)) {
    // x e y inferidos
}

// Record patterns em loops
for (Ponto(var x, var y) : pontos) {
    System.out.println(x + ", " + y);
}
```

### Nested Record Patterns

```java
record Endereco(String cidade, String estado) { }
record Pessoa(String nome, Endereco endereco) { }

// Nested destructuring
if (obj instanceof Pessoa(String nome, Endereco(var cidade, var estado))) {
    System.out.println(nome + " de " + cidade + "/" + estado);
}

// Com guards
String info = switch (obj) {
    case Pessoa(String nome, Endereco(var cidade, _)) 
        when cidade.equals("SP") -> nome + " é de SP";
    case Pessoa(var nome, var endereco) -> nome + " é de " + endereco.cidade();
    default -> "Desconhecido";
};
```

## 🎯 Casos de Uso

### DTO

```java
public record CriarUsuarioRequest(
    @NotBlank String nome,
    @Email String email,
    @Size(min = 8) String senha
) { }

public record UsuarioResponse(
    Long id,
    String nome,
    String email,
    LocalDateTime criadoEm
) { }
```

### Retorno Múltiplo

```java
public record ResultadoDivisao(int quociente, int resto) { }

public ResultadoDivisao dividir(int dividendo, int divisor) {
    return new ResultadoDivisao(dividendo / divisor, dividendo % divisor);
}

var resultado = dividir(17, 5);
resultado.quociente();  // 3
resultado.resto();      // 2
```

### Value Object

```java
public record Dinheiro(BigDecimal valor, String moeda) {
    public Dinheiro {
        Objects.requireNonNull(valor);
        Objects.requireNonNull(moeda);
    }
    
    public Dinheiro somar(Dinheiro outro) {
        if (!moeda.equals(outro.moeda)) {
            throw new IllegalArgumentException("Moedas diferentes");
        }
        return new Dinheiro(valor.add(outro.valor), moeda);
    }
    
    public Dinheiro converter(BigDecimal taxa) {
        return new Dinheiro(valor.multiply(taxa), moeda);
    }
}
```

### Enums como Records

```java
// Enum com comportamento
public enum Operacao {
    SOMA {
        @Override
        public int aplicar(int a, int b) { return a + b; }
    },
    MULTIPLICACAO {
        @Override
        public int aplicar(int a, int b) { return a * b; }
    };
    
    public abstract int aplicar(int a, int b);
}

// Alternativa com record + sealed
public sealed interface Operacao {
    int aplicar(int a, int b);
}

public record Soma() implements Operacao {
    public int aplicar(int a, int b) { return a + b; }
}

public record Multiplicacao() implements Operacao {
    public int aplicar(int a, int b) { return a * b; }
}
```

## ⚖️ Record vs Class

| Recurso | Record | Class |
|---------|--------|-------|
| Imutável | ✅ (final + campos final) | Manual |
| Boilerplate | Zero | Manual |
| Herança | ❌ (implícito final) | ✅ |
| Campos mutáveis | ❌ | ✅ |
| Construtor custom | Parcial | Total |
| Uso ideal | DTOs, VOs, dados | Comportamento |

## ⚠️ Limitações

- Não pode estender outras classes (sempre estende `Record`)
- Não pode ser abstrato
- Campos são implicitamente `final`
- Não pode ter campos de instância adicionais (só estáticos)
- Não suporta `this` antes de delegação de construtor

## 🎯 Boas Práticas

- Use records para DTOs, VOs, retornos múltiplos
- Valide no construtor compacto
- Records devem ser imutáveis por design
- Não use records para entidades JPA (precisam de mutabilidade)
- Use record patterns com switch para código limpo
- Nomeie no singular: `Usuario`, não `Usuarios`
- Documente invariantes no JavaDoc

## 🔗 Relacionado

- [[Classes e Objetos]]
- [[Pattern Matching]]
- [[Java Moderno 17-21 MOC]]
