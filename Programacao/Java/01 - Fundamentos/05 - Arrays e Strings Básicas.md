---
aliases:
  - "Arrays e Strings Básicas"
---
# Arrays e Strings Básicas

> [[Fundamentos MOC]] | [[Métodos e Escopo]]

## 📖 Arrays

Arrays são estruturas de tamanho fixo que armazenam múltiplos valores do **mesmo tipo**.

### Declaração e Criação

```java
// Declaração
int[] numeros;
String[] nomes;

// Criação
numeros = new int[5];        // Array de 5 ints (default: 0)
nomes = new String[3];       // Array de 3 Strings (default: null)

// Declaração + inicialização
int[] idades = {18, 20, 25, 30, 35};
String[] cores = {"Vermelho", "Verde", "Azul"};

// Array de arrays (matriz)
int[][] matriz = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

### Acesso e Manipulação

```java
String[] frutas = {"Maçã", "Banana", "Uva"};

// Acesso (índice começa em 0)
String primeira = frutas[0];  // "Maçã"
String ultima = frutas[frutas.length - 1];  // "Uva"

// Modificação
frutas[1] = "Morango";

// Tamanho
int tamanho = frutas.length;  // propriedade, não método!

// Iteração
for (int i = 0; i < frutas.length; i++) {
    System.out.println(frutas[i]);
}

// Enhanced for
for (String fruta : frutas) {
    System.out.println(fruta);
}
```

### Arrays Multidimensionais

```java
int[][] tabela = new int[3][4];  // 3 linhas, 4 colunas

// Inicialização
for (int i = 0; i < tabela.length; i++) {
    for (int j = 0; j < tabela[i].length; j++) {
        tabela[i][j] = i * j;
    }
}

// Jagged array (linhas de tamanhos diferentes)
int[][] jagged = new int[3][];
jagged[0] = new int[2];
jagged[1] = new int[4];
jagged[2] = new int[3];
```

### Arrays.copyOf e System.arraycopy

```java
int[] original = {1, 2, 3, 4, 5};

// Cópia
int[] copia = Arrays.copyOf(original, original.length);
int[] expandida = Arrays.copyOf(original, 10);  // Expande com zeros

// Cópia parcial
int[] parcial = Arrays.copyOfRange(original, 1, 4);  // {2, 3, 4}
```

### Classe Arrays (java.util)

```java
import java.util.Arrays;

int[] numeros = {5, 2, 8, 1, 9};

// Ordenar
Arrays.sort(numeros);  // [1, 2, 5, 8, 9]

// Busca binária (array deve estar ordenado!)
int index = Arrays.binarySearch(numeros, 8);  // 3

// Preencher
int[] zeros = new int[10];
Arrays.fill(zeros, 0);

// Comparar
int[] a = {1, 2, 3};
int[] b = {1, 2, 3};
boolean igual = Arrays.equals(a, b);  // true

// Print
System.out.println(Arrays.toString(numeros));  // [1, 2, 5, 8, 9]

// Stream (Java 8+)
int soma = Arrays.stream(numeros).sum();
```

## 📝 Strings

String é uma classe **imutável** que representa texto.

### Criação

```java
// Literal (String Pool)
String s1 = "Hello";
String s2 = "Hello";
s1 == s2;  // true (mesma referência no pool)

// new (novo objeto)
String s3 = new String("Hello");
s1 == s3;  // false (objetos diferentes)
s1.equals(s3);  // true (mesmo conteúdo)

// Concatenação
String nome = "João";
String completo = "Olá, " + nome + "!";
String formatado = String.format("Olá, %s! Você tem %d anos.", nome, 25);
```

### Métodos Principais

```java
String texto = "  Hello World  ";

// Informações
texto.length();           // 15
texto.isEmpty();          // false
texto.isBlank();          // false (Java 11, ignora whitespace)
texto.charAt(0);          // ' ' (espaço)
texto.indexOf("World");   // 9
texto.lastIndexOf("o");   // 7

// Transformação
texto.trim();             // "Hello World"
texto.strip();            // "Hello World" (Java 11, Unicode aware)
texto.toUpperCase();      // "  HELLO WORLD  "
texto.toLowerCase();      // "  hello world  "
texto.replace("World", "Java");  // "  Hello Java  "

// Split e substring
String csv = "Ana,Bob,Carol";
String[] nomes = csv.split(",");  // ["Ana", "Bob", "Carol"]

texto.substring(7);       // "World  "
texto.substring(2, 7);    // "Hello"

// Comparação
"abc".equals("abc");      // true
"abc".equalsIgnoreCase("ABC");  // true
"abc".compareTo("abd");   // negativo (vem antes)
"abc".startsWith("ab");   // true
"abc".endsWith("bc");     // true
texto.contains("World");  // true

// Java 11+
"Java".repeat(3);         // "JavaJavaJava"
"abc".lines().count();    // 1 (conta linhas)
```

### StringBuilder e StringBuffer

Para **muitas modificações**, use StringBuilder (não sincronizado, mais rápido).

```java
StringBuilder sb = new StringBuilder();

sb.append("Hello");
sb.append(" ");
sb.append("World");
sb.insert(5, ",");      // "Hello, World"
sb.delete(5, 6);        // "Hello World"
sb.reverse();           // "dlroW olleH"

String resultado = sb.toString();

// Com capacidade inicial (evita realocações)
StringBuilder grande = new StringBuilder(1000);

// StringBuffer (thread-safe, mais lento)
StringBuffer buffer = new StringBuffer();
```

### Text Blocks (Java 15+)

```java
// Antes
String json = "{\n" +
              "  \"nome\": \"João\",\n" +
              "  \"idade\": 25\n" +
              "}";

// Java 15+
String json = """
    {
      "nome": "João",
      "idade": 25
    }
    """;

// SQL
String sql = """
    SELECT nome, email
    FROM usuarios
    WHERE ativo = true
    ORDER BY nome
    """;

// String interpolation NÃO existe, mas use format()
String msg = "Olá, %s!".formatted(nome);
```

### String Pool e intern()

```java
String s1 = "Hello";       // Pool
String s2 = "Hello";       // Pool (mesmo objeto)
String s3 = new String("Hello");  // Heap (novo objeto)

s3 = s3.intern();          // Adiciona ao pool ou retorna existente
s1 == s3;                  // true agora
```

## 🎯 Boas Práticas

- Use arrays para coleções de tamanho fixo
- Prefira `ArrayList` para coleções dinâmicas
- Sempre use `.equals()` para comparar Strings
- Use `StringBuilder` para concatenação em loops
- Use **Text Blocks** para strings multi-linha
- Use `String.format()` ou `.formatted()` para formatação
- Evite `new String()` desnecessário

## 🔗 Relacionado

- [[Collections e Generics]]
- [[Métodos e Escopo]]
