---
aliases:
  - "Objects Math e BigDecimal"
---
# Objects, Math e BigDecimal

> [[APIs Essenciais MOC]] | [[Fundamentos MOC]]

## 📖 Objects (java.util)

Utilitários para manipulação de objetos.

```java
import java.util.Objects;

// Igualdade segura com null
Objects.equals(obj1, obj2);  // true se ambos null, false se um null

// Hash code
Objects.hash(nome, idade, email);  // Combina múltiplos campos

// RequireNonNull
public Pessoa(String nome) {
    this.nome = Objects.requireNonNull(nome, "Nome não pode ser null");
}

// RequireNonNullElse (Java 9+)
String valor = Objects.requireNonNullElse(campo, "padrão");
List<String> lista = Objects.requireNonNullElseGet(lista, ArrayList::new);

// ToString
Objects.toString(obj);           // "null" se obj for null
Objects.toString(obj, "vazio");  // "vazio" se obj for null

// Compare (Java 9+)
int cmp = Objects.compare(a, b, Comparator.comparing(Pessoa::getNome));

// CheckIndex (Java 9+)
Objects.checkIndex(index, lista.size());  // lança se inválido
Objects.checkFromToIndex(from, to, tamanho);
Objects.checkFromIndexSize(from, size, tamanho);

// equals() e hashCode() com Objects
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (o == null || getClass() != o.getClass()) return false;
    Pessoa p = (Pessoa) o;
    return idade == p.idade &&
           Objects.equals(nome, p.nome) &&
           Objects.equals(email, p.email);
}

@Override
public int hashCode() {
    return Objects.hash(nome, email, idade);
}
```

## 📐 Math

Operações matemáticas.

```java
// Básicas
Math.abs(-5);         // 5
Math.max(3, 7);       // 7
Math.min(3, 7);       // 3
Math.round(3.7);      // 4 (long)
Math.round(3.2f);     // 3 (int)

// Potência e raiz
Math.pow(2, 3);       // 8.0
Math.sqrt(16);        // 4.0
Math.cbrt(27);        // 3.0 (raiz cúbica)

// Arredondamento
Math.ceil(3.2);       // 4.0
Math.floor(3.8);      // 3.0
Math.rint(3.5);       // 4.0 (arredonda para par)

// Aleatório
Math.random();        // 0.0 a 1.0
int aleatorio = (int)(Math.random() * 100);  // 0-99

// Trigonométricas
Math.sin(Math.PI / 2);  // 1.0
Math.cos(0);            // 1.0
Math.tan(Math.PI / 4);  // 1.0
Math.toRadians(180);    // 3.14159...
Math.toDegrees(Math.PI); // 180.0

// Logaritmos
Math.exp(1);          // e^1 = 2.718...
Math.log(Math.E);     // ln(e) = 1.0
Math.log10(100);      // 2.0

// Java 8+
Math.addExact(a, b);   // Lança exceção em overflow
Math.subtractExact(a, b);
Math.multiplyExact(a, b);
Math.incrementExact(a);
Math.decrementExact(a);
Math.negateExact(a);

Math.toIntExact(longValue);  // Lança se overflow

// Java 9+
Math.floorDiv(a, b);   // Divisão com floor
Math.floorMod(a, b);   // Módulo com floor
Math.nextUp(d);        // Próximo double
Math.nextDown(d);      // Double anterior
Math.nextAfter(d, direction);  // Próximo na direção
Math.ulp(d);           // Unit in last place

// Constantes
Math.PI;               // 3.141592653589793
Math.E;                // 2.718281828459045
```

## 💰 BigDecimal

Precisão exata para cálculos financeiros.

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.math.MathContext;

// Criar
BigDecimal bd1 = new BigDecimal("19.99");  // String (recomendado)
BigDecimal bd2 = BigDecimal.valueOf(19.99);  // double (OK)
BigDecimal bd3 = new BigDecimal(19.99);  // double (EVITE: imprecisão!)
BigDecimal zero = BigDecimal.ZERO;
BigDecimal one = BigDecimal.ONE;
BigDecimal ten = BigDecimal.TEN;

// Operações (imutável!)
BigDecimal a = new BigDecimal("10.50");
BigDecimal b = new BigDecimal("3.25");

BigDecimal soma = a.add(b);         // 13.75
BigDecimal sub = a.subtract(b);     // 7.25
BigDecimal mult = a.multiply(b);    // 34.1250
BigDecimal div = a.divide(b, 2, RoundingMode.HALF_UP);  // 3.23

// Divisão com precisão
a.divide(b);                        // Lança se dízima
a.divide(b, 2, RoundingMode.HALF_UP);  // 2 casas, arredonda
a.divide(b, MathContext.DECIMAL64);    // Precisão definida

// Rounding Modes
// HALF_UP: 2.5 → 3 (mais comum)
// HALF_DOWN: 2.5 → 2
// HALF_EVEN: 2.5 → 2, 3.5 → 4 (banker's)
// CEILING: 2.1 → 3
// FLOOR: 2.9 → 2
// UP: 2.1 → 3 (afasta de zero)
// DOWN: 2.9 → 2 (aproxima de zero)

// Comparação
a.compareTo(b);           // 1 (a > b)
a.equals(b);              // false

// Nota: compareTo vs equals
new BigDecimal("2.0").equals(new BigDecimal("2.00"));    // false (escala diferente)
new BigDecimal("2.0").compareTo(new BigDecimal("2.00")); // 0 (valor igual)

// Métodos úteis
a.abs();                  // Valor absoluto
a.negate();               // Negação
a.pow(2);                 // a^2
a.sqrt(MathContext.DECIMAL64);  // Raiz quadrada
a.scale();                // Casas decimais (2)
a.setScale(3);            // Define escala
a.setScale(2, RoundingMode.HALF_UP);
a.stripTrailingZeros();   // Remove zeros à direita
a.unscaledValue();        // Remove escala
a.signum();               // -1, 0, ou 1

// Conversão
a.intValue();
a.longValue();
a.doubleValue();
a.toPlainString();        // Sem notação científica
a.toEngineeringString();  // Notação de engenharia

// Preço exemplo
BigDecimal preco = new BigDecimal("19.99");
BigDecimal quantidade = new BigDecimal("5");
BigDecimal subtotal = preco.multiply(quantidade);
BigDecimal taxa = subtotal.multiply(new BigDecimal("0.10"));
BigDecimal total = subtotal.add(taxa)
    .setScale(2, RoundingMode.HALF_UP);
```

### BigInteger

Números inteiros arbitrariamente grandes.

```java
import java.math.BigInteger;

BigInteger big = new BigInteger("99999999999999999999999");
BigInteger fatorial = fatorial(100);

BigInteger a = new BigInteger("100");
BigInteger b = new BigInteger("3");

a.add(b);
a.subtract(b);
a.multiply(b);
a.divide(b);
a.remainder(b);
a.pow(10);
a.gcd(b);
a.isProbablePrime(100);  // Teste de primalidade
a.bitLength();
a.and(b);
a.or(b);
a.xor(b);
a.not();
```

## 🎯 Boas Práticas

- Use `Objects.equals()` para comparação segura com null
- Use `Objects.hash()` para hashCode
- Sempre use `BigDecimal` para valores monetários
- Crie BigDecimal com String ou `valueOf()`
- Especifique RoundingMode em divisões
- Use `Math.addExact()` quando overflow é problema
- `compareTo()` ao invés de `equals()` para BigDecimal
- Evite `new BigDecimal(double)`

## 🔗 Relacionado

- [[APIs Essenciais MOC]]
- [[Fundamentos - Variáveis e Tipos de Dados]]
