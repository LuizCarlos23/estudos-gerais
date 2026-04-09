---
aliases:
  - "Exercícios Avançados"
---
# Exercícios Avançados

> [[Exercícios Intermediários]] | [[Projetos e Prática MOC]]

## 📝 Concorrência

### Exercício 1: Producer-Consumer

```java
public class ProdutorConsumidor {
    private final BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(10);
    
    public void iniciar() throws InterruptedException {
        ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
        
        executor.submit(() -> {
            try {
                for (int i = 0; i < 20; i++) {
                    queue.put(i);
                    System.out.println("Produzido: " + i);
                    Thread.sleep(100);
                }
                queue.put(-1);  // Sentinel
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        
        executor.submit(() -> {
            try {
                while (true) {
                    int item = queue.take();
                    if (item == -1) break;
                    System.out.println("Consumido: " + item);
                    Thread.sleep(200);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        
        executor.shutdown();
        executor.awaitTermination(10, TimeUnit.SECONDS);
    }
}
```

### Exercício 2: Web Scraper Concorrente

```java
public class WebScraper {
    private final HttpClient client = HttpClient.newHttpClient();
    private final ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
    
    public Map<String, String> scrapar(List<String> urls) throws Exception {
        List<CompletableFuture<Map.Entry<String, String>>> futures = urls.stream()
            .map(url -> CompletableFuture.supplyAsync(() -> {
                try {
                    HttpRequest request = HttpRequest.newBuilder()
                        .uri(URI.create(url))
                        .timeout(Duration.ofSeconds(10))
                        .build();
                    
                    HttpResponse<String> response = client.send(request, 
                        BodyHandlers.ofString());
                    
                    return Map.entry(url, response.body());
                } catch (Exception e) {
                    return Map.entry(url, "Erro: " + e.getMessage());
                }
            }, executor))
            .toList();
        
        return futures.stream()
            .map(CompletableFuture::join)
            .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
    }
}
```

## 📝 Generics Avançado

### Exercício 3: Builder Genérico

```java
public class Builder<T> {
    private final Class<T> clazz;
    private final Map<String, Object> values = new HashMap<>();
    
    public Builder(Class<T> clazz) {
        this.clazz = clazz;
    }
    
    public <V> Builder<T> set(String field, V value) {
        values.put(field, value);
        return this;
    }
    
    @SuppressWarnings("unchecked")
    public T build() throws Exception {
        T instance = clazz.getDeclaredConstructor().newInstance();
        
        for (var entry : values.entrySet()) {
            try {
                Field field = clazz.getDeclaredField(entry.getKey());
                field.setAccessible(true);
                field.set(instance, entry.getValue());
            } catch (NoSuchFieldException e) {
                throw new IllegalArgumentException("Campo não existe: " + entry.getKey());
            }
        }
        
        return instance;
    }
}

// Uso
Pessoa pessoa = new Builder<>(Pessoa.class)
    .set("nome", "João")
    .set("idade", 25)
    .build();
```

### Exercício 4: Repository Genérico com JPA

```java
public abstract class AbstractRepository<T, ID> {
    private final EntityManager em;
    private final Class<T> clazz;
    
    protected AbstractRepository(EntityManager em, Class<T> clazz) {
        this.em = em;
        this.clazz = clazz;
    }
    
    public Optional<T> findById(ID id) {
        return Optional.ofNullable(em.find(clazz, id));
    }
    
    public List<T> findAll() {
        return em.createQuery("SELECT e FROM " + clazz.getSimpleName() + " e", clazz)
            .getResultList();
    }
    
    public T save(T entity) {
        if (getId(entity) == null) {
            em.persist(entity);
            return entity;
        } else {
            return em.merge(entity);
        }
    }
    
    public void deleteById(ID id) {
        findById(id).ifPresent(em::remove);
    }
    
    protected abstract Object getId(T entity);
}
```

## 📝 Reflection e Annotations

### Exercício 5: Mini ORM

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface Table {
    String name() default "";
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface Column {
    String name() default "";
    boolean nullable() default true;
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface Id { }

public class MiniORM {
    public static String generateCreateTable(Class<?> clazz) {
        Table table = clazz.getAnnotation(Table.class);
        String tableName = table.name().isEmpty() ? 
            clazz.getSimpleName().toLowerCase() : table.name();
        
        StringBuilder sql = new StringBuilder("CREATE TABLE ");
        sql.append(tableName).append(" (");
        
        List<String> columns = new ArrayList<>();
        for (Field field : clazz.getDeclaredFields()) {
            Column column = field.getAnnotation(Column.class);
            if (column == null) continue;
            
            String columnName = column.name().isEmpty() ? 
                field.getName() : column.name();
            String type = mapType(field.getType());
            String constraints = column.nullable() ? "" : " NOT NULL";
            
            if (field.isAnnotationPresent(Id.class)) {
                constraints += " PRIMARY KEY";
            }
            
            columns.add(columnName + " " + type + constraints);
        }
        
        sql.append(String.join(", ", columns));
        sql.append(")");
        
        return sql.toString();
    }
    
    private static String mapType(Class<?> type) {
        return switch (type.getSimpleName()) {
            case "String" -> "VARCHAR(255)";
            case "int", "Integer" -> "INTEGER";
            case "long", "Long" -> "BIGINT";
            case "double", "Double" -> "DOUBLE";
            case "boolean", "Boolean" -> "BOOLEAN";
            case "LocalDate" -> "DATE";
            case "LocalDateTime" -> "TIMESTAMP";
            default -> "TEXT";
        };
    }
}

// Uso
@Table(name = "usuarios")
public class Usuario {
    @Id
    @Column(name = "id", nullable = false)
    private Long id;
    
    @Column(name = "nome", nullable = false)
    private String nome;
    
    @Column(name = "email")
    private String email;
}

String sql = MiniORM.generateCreateTable(Usuario.class);
// CREATE TABLE usuarios (id BIGINT NOT NULL PRIMARY KEY, nome VARCHAR(255) NOT NULL, email VARCHAR(255))
```

## 📝 Design Patterns

### Exercício 6: Command Pattern

```java
public interface Command {
    void execute();
    void undo();
}

public class Light {
    private boolean on = false;
    
    public void turnOn() { on = true; }
    public void turnOff() { on = false; }
}

public class LightOnCommand implements Command {
    private final Light light;
    
    public LightOnCommand(Light light) {
        this.light = light;
    }
    
    public void execute() { light.turnOn(); }
    public void undo() { light.turnOff(); }
}

public class RemoteControl {
    private Command command;
    
    public void setCommand(Command command) {
        this.command = command;
    }
    
    public void pressButton() {
        command.execute();
    }
    
    public void pressUndo() {
        command.undo();
    }
}

// Uso
Light light = new Light();
Command lightOn = new LightOnCommand(light);
RemoteControl remote = new RemoteControl();
remote.setCommand(lightOn);
remote.pressButton();
remote.pressUndo();
```

## 🎯 Desafios

1. Implementar ConcurrentHashMap do zero
2. Criar DSL para queries SQL
3. Sistema de cache com expiry e LRU
4. Event Sourcing básico
5. Implementar JSON parser
6. Mini framework web com HttpServer
7. Sistema de plugins com ServiceLoader
8. Implementar Circuit Breaker pattern
9. Message Queue simples
10. Implementar Interpreter pattern para expressões matemáticas

## 🔗 Relacionado

- [[Mini-Projetos]]
- [[Desafios]]
- [[Java Avançado MOC]]
