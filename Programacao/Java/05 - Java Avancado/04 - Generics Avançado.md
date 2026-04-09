---
aliases:
  - "Generics Avançado"
---
# Generics Avançado

> [[Java Avançado MOC]] | [[Collections e Generics MOC]]

## 🔒 Wildcards Avançados

```java
// Upper bounded
List<? extends Number> numeros;  // Integer, Double, etc.
// Pode LER como Number
// NÃO pode adicionar (exceto null)

// Lower bounded
List<? super Integer> ints;  // Integer, Number, Object
// Pode ADICIONAR Integer
// Lê como Object

// Unbounded
List<?> qualquer;  // Qualquer tipo
// Só lê como Object
```

### PECS: Producer Extends, Consumer Super

```java
// Producer: você quer LER (extends)
public double soma(List<? extends Number> numeros) {
    return numeros.stream()
        .mapToDouble(Number::doubleValue)
        .sum();
}

// Consumer: você quer ESCREVER (super)
public void adicionar(List<? super Integer> destino, List<Integer> fonte) {
    destino.addAll(fonte);
}

// Ambos
public <T> void copiar(List<? extends T> fonte, List<? super T> destino) {
    for (T item : fonte) {
        destino.add(item);
    }
}

// Collections.copy assinatura real
public static <T> void copy(List<? super T> dest, List<? extends T> src)
```

## 🏭 Type Tokens

```java
// Pattern para preservar tipo genérico em runtime
public class TypeReference<T> {
    private final Type type;
    
    protected TypeReference() {
        // this.getClass().getGenericSuperclass() → ParameterizedType
        Type superclass = getClass().getGenericSuperclass();
        if (superclass instanceof ParameterizedType pt) {
            this.type = pt.getActualTypeArguments()[0];
        } else {
            throw new RuntimeException("Tipo não especificado");
        }
    }
    
    public Type getType() {
        return type;
    }
}

// Uso (Jackson usa isso)
TypeReference<List<String>> ref = new TypeReference<>() {};
Type type = ref.getType();  // java.util.List<java.lang.String>

// Gson
List<String> lista = gson.fromJson(json, new TypeToken<List<String>>(){}.getType());
```

## ⚠️ Limitações dos Generics

```java
// ❌ Não pode instanciar tipo genérico
public <T> T criar() {
    return new T();  // Erro: type erasure
}

// ✅ Workaround com Class
public <T> T criar(Class<T> clazz) throws Exception {
    return clazz.getDeclaredConstructor().newInstance();
}

// ❌ Não pode array de genérico
T[] array = new T[10];  // Erro

// ✅ Workaround
@SuppressWarnings("unchecked")
T[] array = (T[]) new Object[10];

// Ou
List<T> lista = new ArrayList<>();

// ❌ instanceof com tipo genérico
if (obj instanceof List<String>) { }  // Erro

// ✅ Só verificar raw type
if (obj instanceof List) { }

// ❌ Static fields com tipo da classe
public class Caixa<T> {
    private static T item;  // Erro
}

// ❌ Catch de tipo genérico
catch (T e) { }  // Erro

// ✅ Generic exception class
class MinhaException<T> extends Exception { }  // OK se T não usado no throw
```

## 🔗 Bounded Types Avançados

```java
// Múltiplas bounds
public class Numero<T extends Number & Comparable<T>> {
    private T valor;
    
    public boolean eMaiorQue(Numero<T> outro) {
        return valor.compareTo(outro.valor) > 0;
    }
}

// Recursive type parameter
public class Enum<E extends Enum<E>> { }

// Self-bounding
public class Node<T extends Node<T>> {
    private List<T> children = new ArrayList<>();
    
    public void addChild(T child) {
        children.add(child);
    }
}

// Uso
public class TreeNode extends Node<TreeNode> { }
```

## 📊 Bridge Methods

Type erasure cria bridge methods automaticamente.

```java
public class No<T> {
    private T valor;
    
    public void setValor(T valor) {
        this.valor = valor;
    }
}

public class NoString extends No<String> {
    @Override
    public void setValor(String valor) {
        super.setValor(valor);
    }
}

// Bytecode gera:
// void setValor(Object) { setValor((String)obj); }  // Bridge
// void setValor(String) { ... }                     // Real
```

## 🧮 Variance

```java
// Java generics são invariantes
List<String> strings = new ArrayList<>();
List<Object> objects = strings;  // ERRO!

// Mas com wildcards:
List<? extends String> covariante = strings;  // OK
List<? super String> contravariante = objects;  // OK

// Arrays são covariantes
String[] stringArray = new String[10];
Object[] objectArray = stringArray;  // OK (mas perigoso!)
objectArray[0] = 123;  // Compila, mas ArrayStoreException em runtime
```

## 🎯 Patterns Comuns

### Builder com Generics

```java
public class Builder<T> {
    private final Class<T> clazz;
    private final Map<String, Object> values = new HashMap<>();
    
    public Builder(Class<T> clazz) {
        this.clazz = clazz;
    }
    
    public Builder<T> set(String field, Object value) {
        values.put(field, value);
        return this;
    }
    
    public T build() throws Exception {
        T instance = clazz.getDeclaredConstructor().newInstance();
        for (var entry : values.entrySet()) {
            Field field = clazz.getDeclaredField(entry.getKey());
            field.setAccessible(true);
            field.set(instance, entry.getValue());
        }
        return instance;
    }
}

// Uso
Pessoa p = new Builder<>(Pessoa.class)
    .set("nome", "João")
    .set("idade", 25)
    .build();
```

### Repository Genérico

```java
public interface Repository<T, ID> {
    Optional<T> findById(ID id);
    List<T> findAll();
    T save(T entity);
    void deleteById(ID id);
}

public abstract class AbstractJpaRepository<T, ID> implements Repository<T, ID> {
    private final Class<T> clazz;
    
    protected AbstractJpaRepository(Class<T> clazz) {
        this.clazz = clazz;
    }
    
    @Override
    public Optional<T> findById(ID id) {
        // implementação genérica com JPA
    }
}

public class UsuarioRepository extends AbstractJpaRepository<Usuario, Long> {
    public UsuarioRepository() {
        super(Usuario.class);
    }
    
    // Métodos específicos de Usuario
    public Optional<Usuario> findByEmail(String email) { ... }
}
```

## 🎯 Boas Práticas

- Use PECS para escolher wildcards
- Prefira interfaces genéricas a classes
- Documente restrições de tipo
- Evite raw types sempre
- Use `@SuppressWarnings("unchecked")` só quando necessário
- Type tokens para bibliotecas de serialização
- Cuidado com bridge methods em debugging

## 🔗 Relacionado

- [[Collections e Generics MOC]]
- [[Reflection]]
- [[Java Moderno 17-21]]
