---
aliases:
  - "Operadores"
---
# Operadores

> [[Variáveis e Tipos de Dados]] | [[Controle de Fluxo]]

## 📖 Tipos de Operadores

## 1️⃣ Operadores Aritméticos

```java
int a = 10, b = 3;

int soma = a + b;       // 13
int subtracao = a - b;  // 7
int multiplicacao = a * b;  // 30
int divisao = a / b;    // 3 (divisão inteira!)
int resto = a % b;      // 1 (módulo)

double divisaoReal = (double) a / b;  // 3.333...
```

### Incremento/Decremento

```java
int x = 5;
x++;    // 6 (pós-incremento)
++x;    // 7 (pré-incremento)
x--;    // 6 (pós-decremento)
--x;    // 5 (pré-decremento)

// Diferença em expressões
int y = 5;
int z = y++;  // z = 5, y = 6
int w = ++y;  // w = 7, y = 7
```

## 2️⃣ Operadores Relacionais

```java
int a = 10, b = 20;

a == b   // false (igual a)
a != b   // true  (diferente)
a > b    // false (maior que)
a < b    // true  (menor que)
a >= b   // false (maior ou igual)
a <= b   // true  (menor ou igual)
```

⚠️ **Importante**: `==` compara referências para objetos!

```java
String s1 = new String("teste");
String s2 = new String("teste");

s1 == s2      // false (referências diferentes!)
s1.equals(s2) // true  (conteúdo igual)
```

## 3️⃣ Operadores Lógicos

```java
boolean p = true, q = false;

p && q   // false (AND - E lógico)
p || q   // true  (OR - OU lógico)
!p       // false (NOT - negação)
p ^ q    // true  (XOR - OU exclusivo)
```

### Short-circuit (Avaliação preguiçosa)

```java
// && para se o primeiro for false
if (obj != null && obj.metodo()) { ... }

// || para se o primeiro for true
if (isAdmin || usuario.temPermissao()) { ... }
```

## 4️⃣ Operadores de Atribuição

```java
int x = 10;

x += 5;   // x = x + 5   → 15
x -= 3;   // x = x - 3   → 12
x *= 2;   // x = x * 2   → 24
x /= 4;   // x = x / 4   → 6
x %= 4;   // x = x % 4   → 2
```

## 5️⃣ Operadores Bitwise

```java
int a = 5;  // 0000 0101
int b = 3;  // 0000 0011

a & b   // 0000 0001 = 1 (AND)
a | b   // 0000 0111 = 7 (OR)
a ^ b   // 0000 0110 = 6 (XOR)
~a      // 1111 1010 = -6 (NOT)
a << 1  // 0000 1010 = 10 (shift left)
a >> 1  // 0000 0010 = 2  (shift right)
a >>> 1 // 0000 0010 = 2  (unsigned shift right)
```

## 6️⃣ Operador Ternário

```java
int idade = 20;

String resultado = idade >= 18 ? "Maior de idade" : "Menor de idade";

// Equivalente a:
if (idade >= 18) {
    resultado = "Maior de idade";
} else {
    resultado = "Menor de idade";
}

// Encadeado (evite excesso)
String faixa = nota >= 9 ? "A" : nota >= 7 ? "B" : nota >= 5 ? "C" : "D";
```

## 7️⃣ Operador instanceof (Java 16+ com pattern matching)

```java
Object obj = "Hello";

// Forma antiga
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// Java 16+ (Pattern Matching)
if (obj instanceof String s) {
    System.out.println(s.length());
}

// Java 17+ (preview, depois padrão)
String resultado = switch (obj) {
    case String s -> "String: " + s.length();
    case Integer i -> "Inteiro: " + i;
    case null -> "Nulo";
    default -> "Outro";
};
```

## 8️⃣ Operador null-coalescing

```java
// Padrão com ternário
String nome = valor != null ? valor : "padrão";

// Não existe ?? como em C#, mas pode usar:
String resultado = Optional.ofNullable(valor).orElse("padrão");
```

## ⚡ Precedência de Operadores

Do maior para menor:

1. `++` `--` `.` `[]`
2. `++` `--` `+` `-` `!` `~` (unários)
3. `*` `/` `%`
4. `+` `-`
5. `<<` `>>` `>>>`
6. `<` `>` `<=` `>=`
7. `==` `!=`
8. `&`
9. `^`
10. `|`
11. `&&`
12. `||`
13. `? :` (ternário)
14. `=` `+=` `-=` etc.

```java
// Exemplo de precedência
int resultado = 5 + 3 * 2;  // 11, não 16

// Use parênteses para clareza
int total = (5 + 3) * 2;  // 16
```

## 🎯 Boas Práticas

- Use parênteses para clareza mesmo com precedência
- Prefira `&&` e `||` ao invés de `&` e `|` lógicos
- `instanceof` com pattern matching reduz boilerplate
- Não encadeie muitos ternários
- Para comparação de objetos, use `.equals()`

## 🔗 Relacionado

- [[Controle de Fluxo]]
- [[Orientação a Objetos]]
