---
aliases:
  - "Variáveis e Tipos de Dados"
---
# Variáveis e Tipos de Dados

> [[Fundamentos MOC]] | [[Operadores]]

## 📖 O que são Variáveis?

Variáveis são espaços de memória nomeados que armazenam dados. Em Java, toda variável tem um **tipo** definido.

```java
tipo nomeVariavel = valor;
int idade = 25;
```

## 🏷️ Tipos Primitivos

Java possui **8 tipos primitivos**:

### Numéricos Inteiros

| Tipo | Tamanho | Intervalo | Exemplo |
|------|---------|-----------|---------|
| `byte` | 8 bits | -128 a 127 | `byte b = 100;` |
| `short` | 16 bits | -32.768 a 32.767 | `short s = 30000;` |
| `int` | 32 bits | -2³¹ a 2³¹-1 | `int i = 100000;` |
| `long` | 64 bits | -2⁶³ a 2⁶³-1 | `long l = 99999999L;` |

```java
byte idade = 30;
short populacao = 20000;
int distancia = 150000;
long grandesNumeros = 9_223_372_036_854_775_807L; // underscore para legibilidade
```

### Numéricos Reais

| Tipo | Tamanho | Precisão | Exemplo |
|------|---------|----------|---------|
| `float` | 32 bits | ~7 dígitos | `float f = 3.14f;` |
| `double` | 64 bits | ~15 dígitos | `double d = 3.14159;` |

```java
float preco = 19.99f;        // precisa do 'f'
double pi = 3.14159265359;   // default para decimais
double notacaoCientifica = 6.022e23; // notação científica
```

### Outros

| Tipo | Tamanho | Valores | Exemplo |
|------|---------|---------|---------|
| `char` | 16 bits | '\u0000' a '\uffff' | `char c = 'A';` |
| `boolean` | 1 bit | `true` ou `false` | `boolean ativo = true;` |

```java
char letra = 'A';
char emoji = '\u2603'; // ☃ Unicode
char unicode = '\u00E9'; // é

boolean isAtivo = true;
boolean temEstoque = false;
```

## 📊 Tipo Wrapper (Boxing/Unboxing)

Cada primitivo tem uma classe wrapper correspondente:

```java
// Autoboxing (primitivo → wrapper)
Integer obj = 10;
Double precoObj = 19.99;
Boolean ativoObj = true;

// Unboxing (wrapper → primitivo)
int valor = obj;
double preco = precoObj;

// Métodos úteis
String texto = "123";
int numero = Integer.parseInt(texto);
double valorDouble = Double.parseDouble("3.14");
String binario = Integer.toBinaryString(10); // "1010"
int maxInt = Integer.MAX_VALUE;
```

| Primitivo | Wrapper |
|-----------|---------|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

## 🔤 Variáveis de Referência

```java
String nome = "João";         // Cadeia de caracteres
int[] numeros = {1, 2, 3};    // Array
Object obj = new Object();    // Objeto genérico
```

## 📝 Declaração de Variáveis

### Regras de Nomenclatura
- Começa com letra, `_` ou `$`
- Não pode começar com número
- Case sensitive
- Não pode ser palavra reservada
- Convenção: `camelCase`

```java
// Válidos
int idade;
String _nome;
double $preco;
int minhaVariavel;

// Inválidos
// int 1numero;
// int minha-var;
// int class;
```

### Escopo

```java
public class Exemplo {
    // Variável de instância (campo)
    private int contador;
    
    // Variável estática (classe)
    static final double PI = 3.14159;
    
    public void metodo() {
        // Variável local
        int temp = 10;
        
        for (int i = 0; i < 5; i++) {
            // Variável de bloco
            int dentroDoFor = i * 2;
        }
        // 'dentroDoFor' não existe aqui
    }
}
```

## 🔧 `var` - Inferência de Tipo (Java 10+)

```java
var nome = "João";        // String
var idade = 25;           // int
var lista = new ArrayList<String>(); // ArrayList<String>

// Só funciona com variáveis locais
var preco = 19.99;        // OK no método
// var campo = 10;         // ERRO como campo de classe
```

## ⚠️ Pontos de Atenção

### Overflow
```java
int max = Integer.MAX_VALUE;
int overflow = max + 1;  // -2147483648 (volta ao mínimo!)
```

### Precisão de ponto flutuante
```java
double resultado = 0.1 + 0.2;  // 0.30000000000000004 (!)
// Para cálculos financeiros, use BigDecimal
```

### Casting (conversão explícita)
```java
double d = 9.99;
int i = (int) d;  // 9 (trunca, não arredonda)

int valor = 130;
byte b = (byte) valor;  // -126 (overflow!)
```

## 🎯 Boas Práticas

- Use `int` para inteiros no dia a dia
- Use `double` para decimais (exceto finança → `BigDecimal`)
- Use `long` com sufixo `L`
- Use `final` para constantes
- Nomes descritivos: `totalPedidos` ao invés de `tp`
- Inicialize variáveis antes do uso

## 🔗 Relacionado

- [[Operadores]]
- [[Arrays e Strings Básicas]]
