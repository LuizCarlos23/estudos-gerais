---
aliases:
  - "Herança e Polimorfismo"
---
# Herança e Polimorfismo

> [[Classes e Objetos]] | [[Interfaces e Classes Abstratas]]

## 📖 Herança (Inheritance)

Herança permite que uma classe **herde** campos e métodos de outra classe.

```java
// Classe base (pai)
public class Animal {
    protected String nome;
    protected int idade;
    
    public Animal(String nome, int idade) {
        this.nome = nome;
        this.idade = idade;
    }
    
    public void comer() {
        System.out.println(nome + " está comendo");
    }
    
    public void dormir() {
        System.out.println(nome + " está dormindo");
    }
}

// Classe derivada (filha)
public class Cachorro extends Animal {
    private String raca;
    
    public Cachorro(String nome, int idade, String raca) {
        super(nome, idade);  // Chama construtor do pai
        this.raca = raca;
    }
    
    // Método específico
    public void latir() {
        System.out.println(nome + " está latindo: Au au!");
    }
}

// Uso
Cachorro rex = new Cachorro("Rex", 3, "Labrador");
rex.comer();   // Herdado
rex.dormir();  // Herdado
rex.latir();   // Específico
```

## 📊 Hierarquia

```
Object (raiz de tudo)
  └─ Animal
       ├─ Cachorro
       ├─ Gato
       └─ Passaro
```

### `instanceof`

```java
Animal animal = new Cachorro("Rex", 3, "Labrador");

if (animal instanceof Cachorro) {
    Cachorro c = (Cachorro) animal;  // Casting
    c.latir();
}

// Java 16+ com pattern matching
if (animal instanceof Cachorro c) {
    c.latir();  // c já está declarado e cast feito
}
```

## 🔄 Polimorfismo

Polimorfismo = "muitas formas". Um objeto pode assumir diferentes formas.

### Polimorfismo de Subtipo

```java
// Referência do pai, objeto do filho
Animal a1 = new Cachorro("Rex", 3, "Labrador");
Animal a2 = new Gato("Mimi", 2);

a1.comer();  // Come do Cachorro
a2.comer();  // Come do Gato
```

### Override (Sobrescrita)

```java
public class Animal {
    public void emitirSom() {
        System.out.println("Som genérico");
    }
}

public class Cachorro extends Animal {
    @Override
    public void emitirSom() {
        System.out.println("Au au!");
    }
}

public class Gato extends Animal {
    @Override
    public void emitirSom() {
        System.out.println("Miau!");
    }
}

// Uso
Animal a = new Cachorro();
a.emitirSom();  // "Au au!" (polimorfismo)
```

### Regras de Override

- `@Override` é opcional mas **recomendado**
- Mesma assinatura (nome, parâmetros)
- Tipo de retorno compatível (covariante)
- Não pode reduzir visibilidade
- `final` impede override
- `static` não faz override (faz hiding)
- `private` não é herdado

### `super` - Acessar Pai

```java
public class Cachorro extends Animal {
    @Override
    public void emitirSom() {
        super.emitirSom();  // Chama método do pai
        System.out.println("Au au!");
    }
    
    @Override
    public String toString() {
        return super.toString() + " [Cachorro]";
    }
}
```

## 🚫 Herança Múltipla

Java **NÃO** suporta herança múltipla de classes.

```java
// ERRADO
public class Filho extends Pai, Mae { }  // Não compila!

// CERTO: Use interfaces
public class Filho extends Pai implements Comparable, Serializable { }
```

Diamond Problem resolvido com interfaces.

## 📦 Object - Classe Raiz

Toda classe herda implicitamente de `java.lang.Object`.

```java
public class Pessoa {
    @Override
    public boolean equals(Object obj) { ... }
    
    @Override
    public int hashCode() { ... }
    
    @Override
    public String toString() { ... }
    
    @Override
    protected Object clone() throws CloneNotSupportedException { ... }
}
```

## 🎭 Polimorfismo em Arrays e Coleções

```java
Animal[] zoo = new Animal[3];
zoo[0] = new Cachorro("Rex", 3, "Labrador");
zoo[1] = new Gato("Mimi", 2);
zoo[2] = new Passarro("Piu", 1);

for (Animal animal : zoo) {
    animal.emitirSom();  // Cada um emite seu som
}
```

## 🔒 sealed Classes (Java 17+)

Restringe quais classes podem estender.

```java
public sealed class Animal 
    permits Cachorro, Gato, Passaro {
    // Só essas 3 podem estender
}

public final class Cachorro extends Animal { }
public sealed class Gato extends Animal permits Siamês, Persa { }
public non-sealed class Passaro extends Animal { }
```

| Modificador | Significado |
|-------------|-------------|
| `final` | Não pode estender |
| `sealed` | Só as listadas em `permits` |
| `non-sealed` | Aberta para extensões novamente |

[[Java Moderno 17-21 - Sealed Classes]]

## 🎯 Boas Práticas

- Prefira **composição** sobre herança
- Use herança para relacionamentos **é-um** (Cachorro é Animal)
- Use composição para **tem-um** (Carro tem Motor)
- Use `@Override` para documentar sobrescrita
- Chame `super` quando apropriado
- Evite hierarquias profundas (>3 níveis)
- Use `sealed` para hierarquias fechadas

## 🆚 Composição vs Herança

```java
// Herança (é-um)
public class Cachorro extends Animal { }

// Composição (tem-um)
public class Carro {
    private Motor motor;
    private Roda[] rodas;
    
    public Carro() {
        this.motor = new Motor();
        this.rodas = new Roda[4];
    }
}
```

## 🔗 Relacionado

- [[Classes e Objetos]]
- [[Interfaces e Classes Abstrtas]]
- [[Java Moderno 17-21 - Sealed Classes]]
