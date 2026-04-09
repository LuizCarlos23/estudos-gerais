---
aliases:
  - "Interfaces e Classes Abstratas"
---
# Interfaces e Classes Abstratas

> [[Herança e Polimorfismo]] | [[Encapsulamento e Composição]]

## 📖 Classes Abstratas

Classes abstratas **não podem ser instanciadas** diretamente. Servem como base para outras classes.

```java
public abstract class Animal {
    protected String nome;
    
    public Animal(String nome) {
        this.nome = nome;
    }
    
    // Método concreto
    public void dormir() {
        System.out.println(nome + " está dormindo");
    }
    
    // Método abstrato (sem corpo)
    public abstract void emitirSom();
    
    // Método concreto final (não pode ser override)
    public final void respirar() {
        System.out.println(nome + " está respirando");
    }
}

// Subclasse deve implementar métodos abstratos
public class Cachorro extends Animal {
    public Cachorro(String nome) {
        super(nome);
    }
    
    @Override
    public void emitirSom() {
        System.out.println(nome + ": Au au!");
    }
}

// Uso
Animal a = new Cachorro("Rex");  // OK
// Animal b = new Animal();      // ERRO: abstrata
a.emitirSom();  // Polimorfismo
```

### Quando usar Classes Abstratas

- Código compartilhado entre classes relacionadas
- Estado compartilhado (campos não-static)
- Modificadores de acesso não-public
- Métodos não-static

## 📋 Interfaces

Interface é um **contrato** que define o que uma classe deve fazer, não como.

```java
// Interface básica
public interface Desenhavel {
    // Métodos são implicitamente public abstract
    void desenhar();
    
    // Campos são implicitamente public static final
    String COR_PADRAO = "preto";
}

public class Circulo implements Desenhavel {
    @Override
    public void desenhar() {
        System.out.println("Desenhando círculo");
    }
}

// Uso
Desenhavel d = new Circulo();
d.desenhar();
```

### Interface com Métodos Default (Java 8+)

```java
public interface Colecao {
    void adicionar(String item);
    
    // Método default (tem corpo)
    default void adicionarTodos(List<String> items) {
        for (String item : items) {
            adicionar(item);
        }
    }
    
    // Método static
    static Colecao criarVazia() {
        return new ListaColecao();
    }
}
```

### Interface com Métodos Private (Java 9+)

```java
public interface Processador {
    void processar();
    
    // Métodos private para código compartilhado interno
    private void validar() {
        // validação interna
    }
    
    private static void log(String msg) {
        System.out.println(msg);
    }
}
```

## 📊 Múltiplas Interfaces

Uma classe pode implementar **múltiplas** interfaces.

```java
public interface Volavel {
    void voar();
}

public interface Nadavel {
    void nadar();
}

// Herda uma classe, implementa várias interfaces
public class Pato extends Animal implements Volavel, Nadavel {
    @Override
    public void voar() {
        System.out.println("Pato voando");
    }
    
    @Override
    public void nadar() {
        System.out.println("Pato nadando");
    }
}
```

## 🆚 Interface vs Classe Abstrata

| Recurso | Interface | Classe Abstrata |
|---------|-----------|-----------------|
| Instanciação | ❌ | ❌ |
| Campos | Só constantes | Qualquer campo |
| Construtores | ❌ | ✅ |
| Métodos | Default/static | Concretos e abstratos |
| Herança | Múltiplas | Uma só |
| Modificadores | public | Qualquer um |
| Estado | ❌ | ✅ |

### Quando usar cada uma

**Interface:**
- Contrato para classes não relacionadas
- Múltiplas capacidades
- API pública
- Callbacks

**Classe Abstrata:**
- Classes relacionadas (hierarquia)
- Código compartilhado
- Estado compartilhado
- Template method

## 🏷️ Interfaces Funcionais (Java 8+)

Interface com **um único método abstrato**. Pode ser usada com lambdas.

```java
@FunctionalInterface
public interface Calculavel {
    int calcular(int a, int b);
}

// Uso com lambda
Calculavel soma = (a, b) -> a + b;
Calculavel mult = (a, b) -> a * b;

// java.util.function
Predicate<String> isEmpty = String::isEmpty;
Function<String, Integer> length = String::length;
Consumer<String> print = System.out::println;
Supplier<Double> random = Math::random;
BinaryOperator<Integer> sum = Integer::sum;
```

### Interfaces Funcionais Comuns

| Interface | Método | Uso |
|-----------|--------|-----|
| `Predicate<T>` | `test(T)` | Booleano |
| `Consumer<T>` | `accept(T)` | Consome sem retorno |
| `Supplier<T>` | `get()` | Fornece sem entrada |
| `Function<T,R>` | `apply(T)` | Transforma |
| `UnaryOperator<T>` | `apply(T)` | Transforma mesmo tipo |
| `BinaryOperator<T>` | `apply(T,T)` | Dois operandos |

## 🎯 Padrão Marker Interface

Interface vazia como "etiqueta".

```java
public interface Serializavel { }

public class Usuario implements Serializavel {
    private String nome;
}

// Verificação em runtime
if (obj instanceof Serializavel) {
    serializar(obj);
}
```

Exemplos na API: `Serializable`, `Cloneable`, `RandomAccess`

## 🔀 Conflito de Métodos Default

```java
public interface A {
    default void metodo() {
        System.out.println("A");
    }
}

public interface B {
    default void metodo() {
        System.out.println("B");
    }
}

// Deve resolver explicitamente
public class Classe implements A, B {
    @Override
    public void metodo() {
        A.super.metodo();  // Escolhe A
        // ou B.super.metodo()
        // ou implementação própria
    }
}
```

## 📝 sealed Interfaces (Java 17+)

```java
public sealed interface Expr 
    permits Numero, Soma, Subtracao {
}

public record Numero(int valor) implements Expr { }

public record Soma(Expr esq, Expr dir) implements Expr { }

public record Subtracao(Expr esq, Expr dir) implements Expr { }

// Pattern matching exaustivo
int calcular(Expr e) {
    return switch (e) {
        case Numero(int v) -> v;
        case Soma(var esq, var dir) -> calcular(esq) + calcular(dir);
        case Subtracao(var esq, var dir) -> calcular(esq) - calcular(dir);
    };  // Não precisa de default
}
```

## 🎯 Boas Práticas

- Use interfaces para definir contratos
- Prefira interfaces a classes abstratas (mais flexível)
- Use `@FunctionalInterface` para interfaces funcionais
- Use métodos default para evolução de APIs
- Interface pequena e focada (Interface Segregation)
- Documente o comportamento esperado, não apenas assinatura
- Use sealed para hierarquias fechadas e pattern matching

## 🔗 Relacionado

- [[Herança e Polimorfismo]]
- [[Encapsulamento e Composição]]
- [[Java Avançado - Lambda e Functional Interfaces]]
