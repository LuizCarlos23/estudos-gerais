---
aliases:
  - "Annotations"
---
# Annotations

> [[Java Avançado MOC]] | [[Reflection]]

## 📖 O que são Annotations?

Annotations são **metadados** que adicionam informação ao código.

## 🏷️ Annotations Built-in

```java
// Compilador
@Override              // Método sobrescreve pai
@Deprecated            // Código obsoleto
@SuppressWarnings("unchecked")  // Silenciar warnings

// Java 8+
@FunctionalInterface   // Interface funcional
@SafeVarargs           // Suprimir warnings de varargs genéricos
@Repeatable            // Anotação repetível

// Runtime
@Retention(RetentionPolicy.RUNTIME)  // Disponível em runtime
@Target(ElementType.METHOD)          // Onde pode ser aplicada
@Documented                          // Incluída no JavaDoc
@Inherited                           // Herdada por subclasses
```

## 🏗️ Criando Annotations

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)  // Quando disponível
@Target(ElementType.METHOD)          // Onde aplica
@Documented                          // JavaDoc
public @interface LogExecucao {
    String valor() default "";       // Atributo
    int nivel() default 1;
    String[] tags() default {};
}

// Uso
public class Servico {
    @LogExecucao(valor = "Buscar usuário", nivel = 2, tags = {"db", "user"})
    public Usuario buscar(Long id) {
        // ...
    }
}
```

### Retention Policy

```java
@Retention(RetentionPolicy.SOURCE)   // Só no fonte (descartada pelo javac)
@Retention(RetentionPolicy.CLASS)    // Fonte + class (default, não carrega em runtime)
@Retention(RetentionPolicy.RUNTIME)  // Fonte + class + runtime (reflection)
```

### Target

```java
@Target(ElementType.TYPE)           // Classe, interface, enum
@Target(ElementType.FIELD)          // Campo
@Target(ElementType.METHOD)         // Método
@Target(ElementType.PARAMETER)      // Parâmetro
@Target(ElementType.CONSTRUCTOR)    // Construtor
@Target(ElementType.LOCAL_VARIABLE) // Variável local
@Target(ElementType.ANNOTATION_TYPE) // Outra annotation
@Target(ElementType.PACKAGE)        // Pacote
@Target(ElementType.TYPE_PARAMETER) // Tipo genérico (Java 8+)
@Target(ElementType.TYPE_USE)       // Uso de tipo (Java 8+)
@Target({ElementType.METHOD, ElementType.FIELD}) // Múltiplos
```

## 📋 Tipos de Atributos

```java
public @interface Config {
    // Simples
    String nome();
    
    // Com default
    int timeout() default 30;
    
    // Array
    String[] roles() default {"user"};
    
    // Enum
    Nivel nivel() default Nivel.MEDIA;
    
    // Outra annotation
    Autor autor() default @Autor(nome = "Desconhecido");
    
    // Valor especial
    String value();  // Pode omitir nome no uso
}

// Uso
@Config(nome = "Teste", timeout = 60, roles = {"admin", "user"})
public class TesteService { }

// Com value()
@Config("Nome")  // Equivale a @Config(value = "Nome")
```

## 🔄 Annotations Repetíveis (Java 8+)

```java
@Repeatable(Schedules.class)
public @interface Schedule {
    String diaDaSemana() default "segunda";
    int hora() default 9;
}

public @interface Schedules {
    Schedule[] value();
}

// Uso
@Schedule(diaDaSemana = "segunda", hora = 9)
@Schedule(diaDaSemana = "quarta", hora = 14)
public void reuniao() { }
```

## 🔍 Lendo Annotations via Reflection

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Timer {
    String nome();
}

public class Servico {
    @Timer(nome = "buscarUsuario")
    public Usuario buscar(Long id) { }
}

// Leitura
Method method = Servico.class.getMethod("buscar", Long.class);

if (method.isAnnotationPresent(Timer.class)) {
    Timer timer = method.getAnnotation(Timer.class);
    System.out.println(timer.nome());  // "buscarUsuario"
}

// Todas annotations
Annotation[] annotations = method.getAnnotations();
for (Annotation ann : annotations) {
    System.out.println(ann.annotationType().getSimpleName());
}
```

## 🎯 Casos de Uso

### Validação

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface NotNull {
    String message() default "Não pode ser nulo";
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface Size {
    int min() default 0;
    int max() default Integer.MAX_VALUE;
    String message() default "Tamanho inválido";
}

// Validator
public class Validador {
    public static List<String> validar(Object obj) {
        List<String> erros = new ArrayList<>();
        
        for (Field field : obj.getClass().getDeclaredFields()) {
            field.setAccessible(true);
            
            try {
                Object valor = field.get(obj);
                
                if (field.isAnnotationPresent(NotNull.class) && valor == null) {
                    NotNull ann = field.getAnnotation(NotNull.class);
                    erros.add(field.getName() + ": " + ann.message());
                }
                
                if (field.isAnnotationPresent(Size.class) && valor instanceof String s) {
                    Size ann = field.getAnnotation(Size.class);
                    if (s.length() < ann.min() || s.length() > ann.max()) {
                        erros.add(field.getName() + ": " + ann.message());
                    }
                }
            } catch (IllegalAccessException e) {
                erros.add("Erro ao acessar: " + field.getName());
            }
        }
        
        return erros;
    }
}

// Uso
public class Usuario {
    @NotNull(message = "Nome é obrigatório")
    private String nome;
    
    @Size(min = 8, max = 100, message = "Senha deve ter 8-100 caracteres")
    private String senha;
}

List<String> erros = Validador.validar(usuario);
```

### Injeção de Dependência

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface Inject { }

public class Container {
    private Map<Class<?>, Object> beans = new HashMap<>();
    
    public void registrar(Class<?> clazz, Object instance) {
        beans.put(clazz, instance);
    }
    
    public void inject(Object target) {
        for (Field field : target.getClass().getDeclaredFields()) {
            if (field.isAnnotationPresent(Inject.class)) {
                Object bean = beans.get(field.getType());
                if (bean != null) {
                    field.setAccessible(true);
                    try {
                        field.set(target, bean);
                    } catch (IllegalAccessException e) {
                        throw new RuntimeException(e);
                    }
                }
            }
        }
    }
}
```

### Serialização Customizada

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface JsonField {
    String nome() default "";
    boolean ignorar() default false;
}

public class JsonMapper {
    public static String toJson(Object obj) {
        StringBuilder json = new StringBuilder("{");
        boolean first = true;
        
        for (Field field : obj.getClass().getDeclaredFields()) {
            if (field.isAnnotationPresent(JsonField.class)) {
                JsonField ann = field.getAnnotation(JsonField.class);
                
                if (ann.ignorar()) continue;
                
                field.setAccessible(true);
                String nome = ann.nome().isEmpty() ? field.getName() : ann.nome();
                
                try {
                    Object valor = field.get(obj);
                    if (!first) json.append(", ");
                    json.append("\"").append(nome).append("\": ");
                    json.append("\"").append(valor).append("\"");
                    first = false;
                } catch (IllegalAccessException e) {
                    // ignorar
                }
            }
        }
        
        json.append("}");
        return json.toString();
    }
}
```

## 📝 Java 8+ Type Annotations

```java
// TYPE_USE em qualquer uso de tipo
@NonNull String nome = "João";
String email = (@NonNull String) obj;
List<@NotNull String> lista;
void processar(@NotNull String input) throws @Critical IOException { }

// Checker Framework usa para null-safety
```

## 🎯 Boas Práticas

- Use annotations para configuração, não lógica
- Prefira RUNTIME só quando necessário (reflection)
- SOURCE para hints do compilador
- Documente o comportamento esperado das annotations
- Use defaults sensatos
- Não abuse de arrays complexos
- Valide valores no uso (APT ou runtime)
- Considere APT (Annotation Processing Tool) para código gerado

## 🔗 Relacionado

- [[Reflection]]
- [[Java Avançado MOC]]
- [[Boas Práticas e Padrões]]
