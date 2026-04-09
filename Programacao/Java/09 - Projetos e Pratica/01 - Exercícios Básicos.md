---
aliases:
  - "Exercícios Básicos"
---
# Exercícios Básicos

> [[Projetos e Prática MOC]] | [[Fundamentos MOC]]

## 📝 Variáveis e Tipos

### Exercício 1: Conversão de Temperatura

```java
// Converta Celsius para Fahrenheit
// Fórmula: F = C * 1.8 + 32

double celsius = 36.5;
double fahrenheit = celsius * 1.8 + 32;
System.out.printf("%.1f°C = %.1f°F%n", celsius, fahrenheit);
```

### Exercício 2: Troca de Valores

```java
// Troque o valor de duas variáveis sem usar terceira variável
int a = 5;
int b = 10;

a = a + b;  // a = 15
b = a - b;  // b = 5
a = a - b;  // a = 10
```

## 📝 Controle de Fluxo

### Exercício 3: FizzBuzz

```java
// De 1 a 100:
// Múltiplo de 3: Fizz
// Múltiplo de 5: Buzz
// Múltiplo de 15: FizzBuzz

for (int i = 1; i <= 100; i++) {
    if (i % 15 == 0) {
        System.out.println("FizzBuzz");
    } else if (i % 3 == 0) {
        System.out.println("Fizz");
    } else if (i % 5 == 0) {
        System.out.println("Buzz");
    } else {
        System.out.println(i);
    }
}
```

### Exercício 4: Classificação de Notas

```java
// Use switch expression
int nota = 75;

String conceito = switch (nota / 10) {
    case 10, 9 -> "A";
    case 8 -> "B";
    case 7 -> "C";
    case 6 -> "D";
    default -> "F";
};

System.out.println("Conceito: " + conceito);
```

## 📝 Arrays e Strings

### Exercício 5: Palíndromo

```java
// Verifique se uma string é palíndromo

boolean isPalindromo(String texto) {
    String limpo = texto.toLowerCase().replaceAll("\\s+", "");
    String invertido = new StringBuilder(limpo).reverse().toString();
    return limpo.equals(invertido);
}

isPalindromo("Anotaram a data da maratona");  // true
isPalindromo("Hello");  // false
```

### Exercício 6: Estatísticas de Array

```java
// Encontre média, mediana e moda

int[] numeros = {1, 2, 2, 3, 4, 4, 4, 5};

// Média
double media = Arrays.stream(numeros).average().orElse(0);

// Moda (mais frequente)
Map<Integer, Long> frequencia = Arrays.stream(numeros)
    .boxed()
    .collect(Collectors.groupingBy(n -> n, Collectors.counting()));

int moda = frequencia.entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(0);
```

## 📝 Métodos

### Exercício 7: Calculadora

```java
public class Calculadora {
    public static double operar(double a, double b, char operador) {
        return switch (operador) {
            case '+' -> a + b;
            case '-' -> a - b;
            case '*' -> a * b;
            case '/' -> {
                if (b == 0) throw new ArithmeticException("Divisão por zero");
                yield a / b;
            }
            default -> throw new IllegalArgumentException("Operador inválido");
        };
    }
}

Calculadora.operar(10, 3, '+');  // 13.0
Calculadora.operar(10, 3, '/');  // 3.333...
```

### Exercício 8: Fibonacci

```java
// Retorna o n-ésimo número de Fibonacci

// Iterativo
int fibonacci(int n) {
    if (n <= 1) return n;
    
    int a = 0, b = 1;
    for (int i = 2; i <= n; i++) {
        int temp = a + b;
        a = b;
        b = temp;
    }
    return b;
}

// Recursivo
int fibonacciRecursivo(int n) {
    if (n <= 1) return n;
    return fibonacciRecursivo(n - 1) + fibonacciRecursivo(n - 2);
}

fibonacci(10);  // 55
```

## 📝 Orientação a Objetos

### Exercício 9: Conta Bancária

```java
public class ContaBancaria {
    private final String titular;
    private double saldo;
    
    public ContaBancaria(String titular, double saldoInicial) {
        this.titular = titular;
        this.saldo = saldoInicial;
    }
    
    public void depositar(double valor) {
        if (valor <= 0) throw new IllegalArgumentException("Valor deve ser positivo");
        saldo += valor;
    }
    
    public boolean sacar(double valor) {
        if (valor > saldo) return false;
        saldo -= valor;
        return true;
    }
    
    public void transferir(ContaBancaria destino, double valor) {
        if (sacar(valor)) {
            destino.depositar(valor);
        }
    }
    
    public double getSaldo() { return saldo; }
    public String getTitular() { return titular; }
}

// Uso
ContaBancaria conta1 = new ContaBancaria("João", 1000);
ContaBancaria conta2 = new ContaBancaria("Maria", 500);

conta1.transferir(conta2, 200);
```

### Exercício 10: Sistema de Biblioteca

```java
public class Livro {
    private final String titulo;
    private final String autor;
    private boolean emprestado;
    
    public Livro(String titulo, String autor) {
        this.titulo = titulo;
        this.autor = autor;
    }
    
    public void emprestar() {
        if (emprestado) throw new IllegalStateException("Livro já emprestado");
        emprestado = true;
    }
    
    public void devolver() { emprestado = false; }
    
    public boolean isDisponivel() { return !emprestado; }
    public String getTitulo() { return titulo; }
}

public class Biblioteca {
    private final List<Livro> acervo = new ArrayList<>();
    
    public void adicionarLivro(Livro livro) {
        acervo.add(livro);
    }
    
    public List<Livro> buscarPorAutor(String autor) {
        return acervo.stream()
            .filter(l -> l.getAutor().contains(autor))
            .toList();
    }
    
    public List<Livro> getDisponiveis() {
        return acervo.stream()
            .filter(Livro::isDisponivel)
            .toList();
    }
}
```

## 🎯 Desafios Rápidos

1. Verificar se número é primo
2. Calcular fatorial
3. Inverter string sem StringBuilder.reverse()
4. Encontrar maior elemento de array
5. Contar vogais em string
6. Gerar tabuada de um número
7. Converter decimal para binário
8. Verificar se ano é bissexto
9. Ordenar array manualmente (bubble sort)
10. Remover duplicatas de array

## 🔗 Relacionado

- [[Exercícios Intermediários]]
- [[Mini-Projetos]]
- [[Fundamentos MOC]]
