---
aliases:
  - "Modificadores e Controle de Acesso"
---
# Modificadores e Controle de Acesso

> [[Classes e Objetos]] | [[Encapsulamento e Composição]]

## 📖 Modificadores de Acesso

Controlam a **visibilidade** de classes, métodos e campos.

| Modificador | Classe | Pacote | Subclasse | Mundo |
|-------------|--------|--------|-----------|-------|
| `public` | ✅ | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| *(default)* | ✅ | ✅ | ❌ | ❌ |
| `private` | ✅ | ❌ | ❌ | ❌ |

### Exemplos

```java
// public: acessível de qualquer lugar
public class Usuario { }

// default (sem modificador): só no mesmo pacote
class Helper { }

// private: só dentro da classe
public class Conta {
    private double saldo;  // Só Conta acessa
}

// protected: pacote + subclasses
public class Animal {
    protected void comer() { }
}
```

## 📊 Outros Modificadores

### static

Pertence à **classe**, não à instância.

```java
public class Matematica {
    // Campo estático (compartilhado)
    public static final double PI = 3.14159;
    
    // Método estático (não precisa de new)
    public static int somar(int a, int b) {
        return a + b;
    }
    
    // Contador de instâncias
    private static int contador = 0;
    private int id;
    
    public Matematica() {
        contador++;
        this.id = contador;
    }
    
    public static int getContador() {
        return contador;
    }
}

// Uso
Matematica.somar(1, 2);          // Sem new
double pi = Matematica.PI;       // Constante
new Matematica();                // contador = 1
new Matematica();                // contador = 2
```

### final

**Não pode ser alterado**.

```java
// Classe final (não pode estender)
public final class String { }

// Método final (não pode override)
public class Pai {
    public final void metodo() { }
}

// Variável final (não pode reatribuir)
final int MAX = 100;
// MAX = 200;  // ERRO

// Campo final (deve inicializar)
public class Pessoa {
    private final String cpf;
    
    public Pessoa(String cpf) {
        this.cpf = cpf;  // Obrigatório
    }
}
```

### abstract

**Não pode instanciar**, serve como base.

```java
public abstract class Forma {
    public abstract double calcularArea();
}

// Forma f = new Forma();  // ERRO

public class Circulo extends Forma {
    private double raio;
    
    @Override
    public double calcularArea() {
        return Math.PI * raio * raio;
    }
}
```

## 🏗️ Modificadores de Classe

```java
// Classe pública (um por arquivo)
public class Principal { }

// Classe de pacote (visibilidade interna)
class Utilitario { }

// Classe interna estática
public class Externo {
    public static class InternaEstatica { }
}

// Classe interna (inner)
public class Externo {
    public class Interna { }
}

// Classe local (dentro de método)
public void metodo() {
    class Local { }
}

// Classe anônima
Runnable r = new Runnable() {
    @Override
    public void run() { }
};
```

## 📦 Modificadores de Membro

### transient

Ignorado na **serialização**.

```java
public class Usuario implements Serializable {
    private String nome;
    private transient String senha;  // Não serializa
    
    // senha será null ao deserializar
}
```

### volatile

Acesso **thread-safe** para campos.

```java
public class Shared {
    private volatile boolean running = true;
    
    public void stop() {
        running = false;  // Visível para todas threads
    }
    
    public void run() {
        while (running) {
            // working
        }
    }
}
```

### synchronized

**Lock** de método (thread-safe).

```java
public class Contador {
    private int count = 0;
    
    public synchronized void increment() {
        count++;
    }
    
    public synchronized int getCount() {
        return count;
    }
}
```

## 🔒 sealed (Java 17+)

Restringe **herança**.

```java
// Classe sealed (só estas podem estender)
public sealed class Animal 
    permits Cachorro, Gato, Passaro { }

public final class Cachorro extends Animal { }
public final class Gato extends Animal { }
public non-sealed class Passaro extends Animal { }
```

| Modificador | Efeito |
|-------------|--------|
| `final` | Ninguém pode estender |
| `sealed` | Só as listadas em `permits` |
| `non-sealed` | Aberto novamente |

## 📊 Ordem de Modificadores

Convenção: `public protected private abstract static final transient volatile synchronized sealed non-sealed`

```java
public static final int MAX = 100;
private volatile boolean flag;
protected synchronized void metodo() { }
```

## 🎯 Boas Práticas

- Comece com `private`, exponha só o necessário
- Use `static` para métodos utilitários
- Use `final` para constantes e classes imutáveis
- Use `sealed` para hierarquias fechadas
- Evite `public static` mutável
- `volatile` só para campos simples
- Prefira `java.util.concurrent` a `synchronized` manual

## 🔗 Relacionado

- [[Classes e Objetos]]
- [[Encapsulamento e Composição]]
- [[Concorrência e Performance]]
