---
aliases:
  - "Reflection"
---
# Reflection

> [[Java Avançado MOC]] | [[Annotations]]

## 📖 O que é Reflection?

Reflection permite **inspecionar e manipular** classes, métodos, campos e construtores em **runtime**.

## 🔍 Inspecionar Classes

```java
// Obter Class object
Class<?> clazz = Pessoa.class;              // Compile-time
Class<?> clazz2 = pessoa.getClass();        // Runtime
Class<?> clazz3 = Class.forName("com.example.Pessoa");  // Por nome

// Informações
clazz.getName();         // "com.example.Pessoa"
clazz.getSimpleName();   // "Pessoa"
clazz.getPackageName();  // "com.example"

clazz.isInterface();
clazz.isEnum();
clazz.isRecord();       // Java 16+
clazz.isSealed();       // Java 17+
clazz.isPrimitive();
clazz.isArray();
clazz.isAnnotation();

clazz.getModifiers();    // int com flags
Modifier.isPublic(clazz.getModifiers());
Modifier.isAbstract(clazz.getModifiers());
Modifier.isFinal(clazz.getModifiers());

// Superclasse e interfaces
Class<?> superclass = clazz.getSuperclass();
Class<?>[] interfaces = clazz.getInterfaces();
```

## 📋 Construtores

```java
// Obter construtores
Constructor<?>[] construtores = clazz.getConstructors();  // public
Constructor<?>[] todos = clazz.getDeclaredConstructors(); // todos

Constructor<?> ctor = clazz.getConstructor(String.class, int.class);
Constructor<?> ctor2 = clazz.getDeclaredConstructor(String.class);

// Criar instância
Pessoa p = (Pessoa) ctor.newInstance("João", 25);

// Construtor privado
ctor2.setAccessible(true);  // Bypass check
Pessoa p2 = (Pessoa) ctor2.newInstance("Maria");
```

## 🎭 Métodos

```java
// Obter métodos
Method[] metodos = clazz.getMethods();  // public + herdados
Method[] todos = clazz.getDeclaredMethods(); // só declarados

Method metodo = clazz.getMethod("getNome");  // public
Method privado = clazz.getDeclaredMethod("calcular", int.class);

// Invocar
Pessoa pessoa = new Pessoa("João");
String nome = (String) metodo.invoke(pessoa);

// Método privado
privado.setAccessible(true);
int resultado = (int) privado.invoke(pessoa, 10);

// Informações do método
metodo.getName();           // "getNome"
metodo.getReturnType();     // class java.lang.String
metodo.getParameterCount(); // 0
metodo.getParameterTypes(); // [int.class, String.class]
metodo.getModifiers();
Modifier.isStatic(metodo.getModifiers());

// Verificar anotações
metodo.isAnnotationPresent(Deprecated.class);
Deprecated ann = metodo.getAnnotation(Deprecated.class);
```

## 📦 Campos (Fields)

```java
// Obter campos
Field[] campos = clazz.getFields();  // public
Field[] todos = clazz.getDeclaredFields(); // todos

Field campo = clazz.getField("publicField");
Field privado = clazz.getDeclaredField("saldo");

// Ler valor
Pessoa pessoa = new Pessoa("João", 25);
String nome = (String) campo.get(pessoa);

// Modificar valor (se não for final)
campo.set(pessoa, "Maria");

// Campo privado
privado.setAccessible(true);
double saldo = (double) privado.get(pessoa);
privado.set(pessoa, 1000.0);

// Informações
campo.getName();        // "nome"
campo.getType();        // class java.lang.String
campo.getModifiers();
Modifier.isFinal(campo.getModifiers());
Modifier.isStatic(campo.getModifiers());
Modifier.isPublic(campo.getModifiers());
```

## 🏭 Criando Objetos Dinamicamente

```java
// Via construtor
Class<?> clazz = Class.forName("com.example.Pessoa");
Constructor<?> ctor = clazz.getConstructor(String.class, int.class);
Pessoa p = (Pessoa) ctor.newInstance("João", 25);

// Via newInstance() (só construtor padrão)
Pessoa p2 = (Pessoa) clazz.getDeclaredConstructor().newInstance();

// Array dinâmico
String[] array = (String[]) Array.newInstance(String.class, 10);
Array.set(array, 0, "Hello");
String valor = (String) Array.get(array, 0);
```

## 📝 Modificando em Runtime

```java
public class Config {
    private static boolean debug = false;
}

// Modificar campo estático privado
Field field = Config.class.getDeclaredField("debug");
field.setAccessible(true);
field.setBoolean(null, true);  // null para estático
```

⚠️ **Java 9+**: Módulos podem bloquear `setAccessible()`.

## 🎯 Casos de Uso

### Frameworks

```java
// JPA/Hibernate
@Entity
public class Usuario {
    @Id
    private Long id;
    
    @Column(name = "nome_completo")
    private String nome;
}

// Framework lê anotações via reflection e mapeia para SQL

// Spring
@Autowired
private Servico servico;  // Injeta via reflection

// Jackson/Gson
String json = objectMapper.writeValueAsString(obj);  // Reflection para serializar
Pessoa p = objectMapper.readValue(json, Pessoa.class);  // Reflection para deserializar
```

### Utility Method

```java
// ToString via reflection
public static String toString(Object obj) {
    StringBuilder sb = new StringBuilder();
    sb.append(obj.getClass().getSimpleName()).append("{");
    
    for (Field field : obj.getClass().getDeclaredFields()) {
        field.setAccessible(true);
        try {
            sb.append(field.getName())
              .append("=")
              .append(field.get(obj))
              .append(", ");
        } catch (IllegalAccessException e) {
            sb.append(field.getName()).append=<inacessível>, ");
        }
    }
    
    sb.append("}");
    return sb.toString();
}
```

### Clone Genérico

```java
public static <T> T clone(T obj) throws Exception {
    Class<?> clazz = obj.getClass();
    T clone = (T) clazz.getDeclaredConstructor().newInstance();
    
    for (Field field : clazz.getDeclaredFields()) {
        field.setAccessible(true);
        field.set(clone, field.get(obj));
    }
    
    return clone;
}
```

## ⚠️ Limitações e Cuidados

```java
// ❌ Performance (mais lento)
Method method = obj.getClass().getMethod("calcular");
method.invoke(obj);  // 10-100x mais lento que chamada direta

// ❌ Segurança (pode falhar)
field.setAccessible(true);  // SecurityException em ambientes restritos

// ❌ Type safety
Object result = method.invoke(obj, args);  // Cast manual

// ❌ Manutenção (refactoring quebra)
Method m = clazz.getMethod("oldName");  // Renomear método quebra

// ❌ Java 9+ modules
// module-info.java pode proibir reflection
```

### Alternativas Modernas

```java
// Method Handles (Java 7+, mais rápido)
MethodHandle handle = MethodHandles.lookup()
    .findVirtual(Pessoa.class, "getNome", MethodType.methodType(String.class));
String nome = (String) handle.invoke(pessoa);

// VarHandle (Java 9+, para campos)
VarHandle handle = MethodHandles.lookup()
    .findVarHandle(Pessoa.class, "nome", String.class);
String nome = (String) handle.get(pessoa);
```

## 🎯 Boas Práticas

- Evite reflection em código de produção (prefira interfaces)
- Use para frameworks e utilities, não lógica de negócio
- Cache Method/Field/Constructor para performance
- Use `setAccessible(true)` com cuidado (segurança)
- Prefira MethodHandles a Reflection quando possível
- Documente dependências em reflection (frágil a refactoring)
- Teste bem código que usa reflection

## 🔗 Relacionado

- [[Annotations]]
- [[Java Avançado MOC]]
- [[Java Moderno 17-21]]
