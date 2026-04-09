---
aliases:
  - "Lambda e Functional Interfaces"
---
# Lambda e Functional Interfaces

> [[Java Avançado MOC]] | [[Collections e Generics MOC]]

## 📖 Lambdas (Java 8+)

Expressões lambda permitem funções como dados.

```java
// Antes (classe anônima)
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("Hello");
    }
};

// Depois (lambda)
Runnable r = () -> System.out.println("Hello");

// Sintaxe
(parametros) -> { corpo }
(parametros) -> expressao

// Exemplos
(int a, int b) -> { return a + b; }
(a, b) -> a + b           // Inferência + return implícito
s -> s.length()           // Um parâmetro: sem ()
() -> 42                  // Sem parâmetros
(x, y) -> {               // Múltiplas linhas
    int result = x + y;
    System.out.println(result);
    return result;
}
```

## 📋 Functional Interfaces

Interface com **um método abstrato**.

```java
@FunctionalInterface
public interface Calculavel {
    int calcular(int a, int b);
    // Pode ter métodos default, static, private
    default String descricao() {
        return "Calculo genérico";
    }
}

// Uso
Calculavel soma = (a, b) -> a + b;
Calculavel mult = (a, b) -> a * b;
```

### java.util.function

| Interface | Método | Exemplo |
|-----------|--------|---------|
| `Predicate<T>` | `boolean test(T)` | `s -> s.isEmpty()` |
| `Consumer<T>` | `void accept(T)` | `s -> System.out.println(s)` |
| `Supplier<T>` | `T get()` | `() -> new Object()` |
| `Function<T,R>` | `R apply(T)` | `s -> s.length()` |
| `UnaryOperator<T>` | `T apply(T)` | `s -> s.toUpperCase()` |
| `BinaryOperator<T>` | `T apply(T,T)` | `(a,b) -> a + b` |
| `BiPredicate<T,U>` | `boolean test(T,U)` | `(s,n) -> s.length() > n` |
| `BiConsumer<T,U>` | `void accept(T,U)` | `(k,v) -> map.put(k,v)` |
| `BiFunction<T,U,R>` | `R apply(T,U)` | `(s,n) -> s.substring(n)` |

### Primitive Specializations

```java
// Int
IntPredicate isEven = n -> n % 2 == 0;
IntConsumer print = n -> System.out.println(n);
IntSupplier random = () -> (int)(Math.random() * 100);
IntFunction<String> toString = n -> "Número: " + n;
IntUnaryOperator square = n -> n * n;
IntBinaryOperator sum = (a, b) -> a + b;

// Long, Double também existem
LongPredicate, DoubleConsumer, etc.
```

## 🔗 Method References

Atalho para lambdas que só chamam um método.

```java
// Lambda → Method Reference
s -> System.out.println(s)     → System.out::println
s -> s.toUpperCase()           → String::toUpperCase
(a, b) -> Math.max(a, b)       → Math::max
p -> p.getNome()               → Pessoa::getNome
() -> new ArrayList()          → ArrayList::new

// Tipos
// Static
Function<String, Integer> parse = Integer::parseInt;

// Instância específica
List<String> lista = new ArrayList<>();
Consumer<String> add = lista::add;

// Instância arbitrária
Function<String, Integer> length = String::length;

// Construtor
Supplier<List<String>> factory = ArrayList::new;
Function<String, Integer> converter = Integer::new;
BiFunction<String, Integer, String> repeat = String::new;  // new String(str, times)
```

## ⚙️ Composição de Funções

```java
// Function
Function<String, Integer> length = String::length;
Function<Integer, Boolean> isEven = n -> n % 2 == 0;

// Compose (aplica o argumento no primeiro)
Function<String, Boolean> composed = isEven.compose(length);
composed.apply("Hello");  // isEven(length("Hello")) = isEven(5) = false

// AndThen (aplica o argumento no segundo)
Function<String, Boolean> chained = length.andThen(isEven);
chained.apply("Hello");  // isEven(length("Hello")) = false

// Predicate
Predicate<String> isEmpty = String::isEmpty;
Predicate<String> isLong = s -> s.length() > 10;

Predicate<String> isEmptyOrLong = isEmpty.or(isLong);
Predicate<String> notEmptyAndShort = isEmpty.negate().and(isLong.negate());

// Consumer
Consumer<String> print = System.out::println;
Consumer<String> log = s -> logger.info(s);
Consumer<String> both = print.andThen(log);

// BinaryOperator
BinaryOperator<Integer> max = Integer::max;
```

## 📝 Exemplos Práticos

### Collections + Lambda

```java
List<String> nomes = new ArrayList<>(List.of("Ana", "Bob", "Carol"));

// Sort
nomes.sort((a, b) -> a.compareTo(b));
nomes.sort(String::compareTo);

// forEach
nomes.forEach(System.out::println);

// removeIf
nomes.removeIf(s -> s.startsWith("A"));

// replaceAll
nomes.replaceAll(String::toUpperCase);
```

### Custom Functional Interface

```java
@FunctionalInterface
public interface Validator<T> {
    boolean isValid(T value);
    
    default Validator<T> and(Validator<T> other) {
        return v -> isValid(v) && other.isValid(v);
    }
    
    default Validator<T> or(Validator<T> other) {
        return v -> isValid(v) || other.isValid(v);
    }
    
    default Validator<T> negate() {
        return v -> !isValid(v);
    }
}

// Uso
Validator<String> notEmpty = s -> s != null && !s.isEmpty();
Validator<String> maxLength = s -> s.length() <= 100;
Validator<String> hasLetters = s -> s.matches(".*[a-zA-Z].*");

Validator<String> valid = notEmpty.and(maxLength).and(hasLetters);
valid.test("Hello");  // true
```

## 🎯 Closures e Effective Final

```java
int multiplicador = 10;  // Efetivamente final

IntFunction<Integer> func = x -> x * multiplicador;

// multiplicador = 20;  // Se descomentar, ERRO de compilação

// Variável capturada deve ser final ou efetivamente final
```

## ⚡ Performance

- Lambdas são **mais lentos na primeira chamada** (criação)
- Depois são **iguais ou mais rápidos** que classes anônimas
- Method references são ligeiramente mais rápidos que lambdas equivalentes
- Use lambdas para legibilidade, não só performance

## 🎯 Boas Práticas

- Prefira method references a lambdas quando possível
- Mantenha lambdas curtos (1-3 linhas)
- Use interfaces de `java.util.function`
- Não modifique estado externo em lambdas de streams
- Lambdas devem ser stateless e sem side effects
- Use `@FunctionalInterface` para documentar
- Prefira funções puras (mesma entrada → mesma saída)

## 🔗 Relacionado

- [[Java Avançado MOC]]
- [[Stream API]]
- [[Java Moderno 17-21]]
