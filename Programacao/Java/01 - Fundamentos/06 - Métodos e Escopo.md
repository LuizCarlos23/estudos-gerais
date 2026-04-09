---
aliases:
  - "Métodos e Escopo"
---
# Métodos e Escopo

> [[Arrays e Strings Básicas]] | [[Orientação a Objetos]]

## 📖 O que são Métodos?

Métodos são blocos de código reutilizáveis que executam uma tarefa específica.

## Declaração

```java
[modificador] [static] tipoRetorno nomeMetodo(parametros) {
    // corpo
    return valor;
}

// Exemplos
public int somar(int a, int b) {
    return a + b;
}

private void imprimir(String msg) {
    System.out.println(msg);
}

static double converter(double celsius) {
    return celsius * 1.8 + 32;
}
```

## Componentes

```java
public static int calcular(int base, double fator) {
// ↑        ↑     ↑         ↑            ↑
// |        |     |         |            └─ Parâmetros
// |        |     |         └─ Nome
// |        |     └─ Tipo de retorno
// |        └─ Modificador (classe)
// └─ Modificador de acesso
```

## Tipos de Retorno

### Com retorno

```java
int quadrado(int n) {
    return n * n;
}

String saudacao(String nome) {
    return "Olá, " + nome;
}
```

### void (sem retorno)

```java
void imprimir(String msg) {
    System.out.println(msg);
    // return implícito no final
}

void sair() {
    if (condicao) return;  // Saída antecipada
    System.out.println("Continuando...");
}
```

### Múltiplos valores (records, Java 16+)

```java
// Record como retorno
record Resultado(int soma, double media) {}

Resultado calcular(int[] numeros) {
    int soma = 0;
    for (int n : numeros) soma += n;
    return new Resultado(soma, (double) soma / numeros.length);
}

// Uso
Resultado r = calcular(new int[]{1, 2, 3, 4, 5});
System.out.println(r.soma());   // 15
System.out.println(r.media());  // 3.0
```

## Parâmetros

### Passagem por valor

Java é **sempre** pass-by-value.

```java
void modificar(int valor) {
    valor = 100;  // Não afeta o original
}

void modificarArray(int[] array) {
    array[0] = 100;  // AFETA o original (referência copiada)
}

int x = 50;
modificar(x);
// x continua 50

int[] nums = {1, 2, 3};
modificarArray(nums);
// nums[0] agora é 100
```

### Varargs (número variável de argumentos)

```java
int somar(int... numeros) {
    int total = 0;
    for (int n : numeros) total += n;
    return total;
}

somar(1, 2);         // 3
somar(1, 2, 3, 4);   // 10
somar();             // 0

// String.format usa varargs
String formatado = String.format("%s tem %d anos", "João", 25);
```

### Parâmetros nomeados não existem, mas...

```java
// Padrão: Builders para muitos parâmetros
Usuario usuario = Usuario.builder()
    .nome("João")
    .email("joao@email.com")
    .idade(25)
    .build();
```

## Sobrecarga (Overloading)

Mesmo nome, diferentes parâmetros.

```java
int somar(int a, int b) {
    return a + b;
}

double somar(double a, double b) {
    return a + b;
}

int somar(int... numeros) {
    return Arrays.stream(numeros).sum();
}

// Chamada decide pelo tipo/número de parâmetros
somar(1, 2);          // int
somar(1.5, 2.5);      // double
somar(1, 2, 3, 4);    // varargs
```

## Escopo de Variáveis

### Variáveis de Instância (Campos)

```java
public class Contador {
    private int total;           // Campo (escopo da instância)
    private static int contador; // Campo estático (escopo da classe)
    
    public void incrementar() {
        total++;      // Acesso direto
        contador++;
    }
}
```

### Variáveis Locais

```java
public void metodo() {
    int x = 10;  // Local, só existe neste método
    
    if (x > 5) {
        int y = 20;  // Local ao bloco
        System.out.println(x + y);  // OK
    }
    // System.out.println(y);  // ERRO: y fora do escopo
}
```

### Sombreamento (Shadowing)

```java
public class Pessoa {
    private String nome;
    
    public void setNome(String nome) {
        this.nome = nome;  // 'this' diferencia do parâmetro
    }
}
```

### Variáveis em Loops

```java
for (int i = 0; i < 10; i++) {
    int temp = i * 2;
    // temp e i existem apenas dentro do for
}
// i e temp não existem aqui

// Enhanced for
String[] nomes = {"A", "B", "C"};
for (String nome : nomes) {
    System.out.println(nome);
}
// nome não existe aqui
```

### Efectivamente Final (Java 8+)

Variáveis usadas em lambdas devem ser final ou efetivamente final.

```java
int multiplicador = 10;  // Efetivamente final

IntFunction<Integer> func = x -> x * multiplicador;  // OK

// multiplicador = 20;  // Se descomentar, erro no lambda
```

## Métodos Especiais

### main

```java
public static void main(String[] args) {
    // Ponto de entrada da aplicação
    // args = argumentos da linha de comando
}

// Execução: java MeuPrograma arg1 arg2
// args[0] = "arg1", args[1] = "arg2"
```

### Construtor

```java
public class Pessoa {
    private String nome;
    private int idade;
    
    // Construtor
    public Pessoa(String nome, int idade) {
        this.nome = nome;
        this.idade = idade;
    }
    
    // Construtor sobrecarregado
    public Pessoa(String nome) {
        this(nome, 0);  // Chama outro construtor
    }
    
    // Construtor padrão (se nenhum outro existir)
    public Pessoa() {
        this("Desconhecido");
    }
}
```

## Modificadores de Acesso

| Modificador | Classe | Pacote | Subclasse | Mundo |
|-------------|--------|--------|-----------|-------|
| `public` | ✅ | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| *(default)* | ✅ | ✅ | ❌ | ❌ |
| `private` | ✅ | ❌ | ❌ | ❌ |

## Métodos de Classe vs Instância

```java
public class Matematica {
    // Método de instância (precisa de objeto)
    public int somar(int a, int b) {
        return a + b;
    }
    
    // Método de classe (não precisa de objeto)
    public static int multiplicar(int a, int b) {
        return a * b;
    }
}

// Uso
Matematica mat = new Matematica();
mat.somar(1, 2);              // Instância

Matematica.multiplicar(3, 4); // Classe (sem new)
```

## 🎯 Boas Práticas

- Métodos curtos (máx 20-30 linhas)
- Uma responsabilidade por método
- Nomes descritivos: `calcularSalario()`, `isValidar()`
- Use `static` quando não depender de estado de instância
- Evite muitos parâmetros (use Builder ou objetos)
- Documente com JavaDoc para APIs públicas
- Use sobrecarga com cuidado (não confunda leitores)

## 🔗 Relacionado

- [[Orientação a Objetos]]
- [[Java Avançado - Lambda e Functional Interfaces]]
