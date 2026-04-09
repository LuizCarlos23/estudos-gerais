---
aliases:
  - "Classes e Objetos"
---
# Classes e Objetos

> [[Orientação a Objetos MOC]] | [[Herança e Polimorfismo]]

## 📖 O que são Classes?

Classes são **modelos** ou **moldes** que definem a estrutura e comportamento de objetos.

```java
// Sintaxe básica
public class Pessoa {
    // Atributos (estado)
    String nome;
    int idade;
    String email;
    
    // Método (comportamento)
    void apresentar() {
        System.out.println("Olá, sou " + nome);
    }
}
```

## 🏗️ Criando Objetos

```java
// Instanciação
Pessoa pessoa = new Pessoa();
pessoa.nome = "João";
pessoa.idade = 25;
pessoa.apresentar();

// Cada 'new' cria um objeto diferente
Pessoa p1 = new Pessoa();
Pessoa p2 = new Pessoa();
p1 == p2;  // false (objetos diferentes)
```

## 🏗️ Construtores

Construtores inicializam objetos.

```java
public class Pessoa {
    private String nome;
    private int idade;
    
    // Construtor
    public Pessoa(String nome, int idade) {
        this.nome = nome;
        this.idade = idade;
    }
    
    // Sobrecarga de construtor
    public Pessoa(String nome) {
        this(nome, 0);  // this() chama outro construtor
    }
    
    // Construtor padrão (só existe se nenhum outro for definido)
    public Pessoa() {
        this("Desconhecido");
    }
}

// Uso
Pessoa p1 = new Pessoa("João", 25);
Pessoa p2 = new Pessoa("Maria");
Pessoa p3 = new Pessoa();
```

### Regras de Construtores

- Mesmo nome da classe
- Sem tipo de retorno (nem void)
- Pode ter sobrecarga
- Se definir um construtor, o padrão some
- `this()` chama outro construtor da mesma classe
- `super()` chama construtor da classe pai

## 📦 Atributos (Campos)

### Tipos de Campos

```java
public class Exemplo {
    // Instância (cada objeto tem o seu)
    private int contador;
    
    // Estático (compartilhado entre todos)
    private static int total;
    
    // Constante (não muda após inicialização)
    private final String id;
    
    // Estático constante (uma cópia para classe)
    private static final double PI = 3.14159;
    
    public Exemplo(String id) {
        this.id = id;  // final deve ser inicializado
    }
}
```

### Modificadores de Campo

| Modificador | Significado |
|-------------|-------------|
| `private` | Só a classe acessa |
| `protected` | Classe + subclasses + pacote |
| `public` | Acesso livre |
| `static` | Pertence à classe, não instância |
| `final` | Não pode ser alterado |
| `transient` | Ignorado na serialização |
| `volatile` | Acesso thread-safe |

## 🎭 Métodos

### Tipos de Métodos

```java
public class Calculadora {
    
    // Método de instância (precisa de objeto)
    public int somar(int a, int b) {
        return a + b;
    }
    
    // Método estático (da classe)
    public static double sqrt(double valor) {
        return Math.sqrt(valor);
    }
    
    // Método final (não pode ser override)
    public final int getVersao() {
        return 1;
    }
}

// Uso
Calculadora calc = new Calculadora();
calc.somar(1, 2);             // Instância

Calculadora.sqrt(16);         // Classe (sem new)
```

### Sobrecarga (Overloading)

```java
public class Impressora {
    void imprimir(int valor) {
        System.out.println("Int: " + valor);
    }
    
    void imprimir(String valor) {
        System.out.println("String: " + valor);
    }
    
    void imprimir(int... valores) {
        for (int v : valores) System.out.print(v + " ");
    }
}

// Java decide qual chamar baseado nos parâmetros
Impressora imp = new Impressora();
imp.imprimir(10);       // int
imp.imprimir("texto");  // String
imp.imprimir(1, 2, 3);  // varargs
```

## 🧱 Blocos de Inicialização

```java
public class Exemplo {
    private static int staticVar;
    private int instanciaVar;
    
    // Bloco estático (executa uma vez, quando classe é carregada)
    static {
        staticVar = 100;
        System.out.println("Bloco estático");
    }
    
    // Bloco de instância (executa antes do construtor)
    {
        instanciaVar = 50;
        System.out.println("Bloco de instância");
    }
}
```

## 📊 `this` - Referência Própria

```java
public class Pessoa {
    private String nome;
    private int idade;
    
    public Pessoa(String nome, int idade) {
        this.nome = nome;       // Diferencia parâmetro de campo
        this.idade = idade;
    }
    
    public Pessoa() {
        this("Desconhecido", 0); // Chama outro construtor
    }
    
    public Pessoa retornarEsta() {
        return this;  // Retorna referência a si mesmo
    }
}
```

## 🏭 Método toString()

```java
public class Pessoa {
    private String nome;
    private int idade;
    
    @Override
    public String toString() {
        return "Pessoa{nome='%s', idade=%d}".formatted(nome, idade);
    }
}

Pessoa p = new Pessoa("João", 25);
System.out.println(p);  // Pessoa{nome='João', idade=25}
```

## 📋 Classe Record (Java 16+)

Para classes que são apenas dados:

```java
// Imutável, gera automaticamente: construtor, getters, equals, hashCode, toString
public record Pessoa(String nome, int idade) {}

// Uso
Pessoa p = new Pessoa("João", 25);
System.out.println(p.nome());     // Getter
System.out.println(p);            // toString automático
```

[[Java Moderno 17-21 - Records]]

## ⚖️ Igualdade de Objetos

```java
public class Pessoa {
    private String cpf;
    
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        Pessoa outra = (Pessoa) obj;
        return Objects.equals(cpf, outra.cpf);
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(cpf);
    }
}

// Uso
Pessoa p1 = new Pessoa("123");
Pessoa p2 = new Pessoa("123");

p1 == p2;          // false (referências diferentes)
p1.equals(p2);     // true (conteúdo igual)
```

⚠️ **Sempre sobrescreva `hashCode()` quando sobrescrever `equals()`**

## 🎯 Boas Práticas

- Use construtores para garantir estado válido
- Prefira `private` para campos, exponha via getters/setters se necessário
- Classes imutáveis são thread-safe (use `final`)
- Sobrescreva `equals()`, `hashCode()`, `toString()`
- Use Records para DTOs e dados simples
- Nomes de classe no singular e PascalCase
- Uma classe, uma responsabilidade

## 🔗 Relacionado

- [[Herança e Polimorfismo]]
- [[Interfaces e Classes Abstratas]]
- [[Encapsulamento e Composição]]
