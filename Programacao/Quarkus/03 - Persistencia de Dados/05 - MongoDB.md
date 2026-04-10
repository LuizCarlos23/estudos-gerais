# MongoDB

> [[01 - Hibernate ORM com Panache]] | [[00 - Persistencia MOC]]

## 📖 MongoDB com Panache

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-mongodb-panache</artifactId>
</dependency>
```

```properties
quarkus.mongodb.connection-string=mongodb://localhost:27017
quarkus.mongodb.database=meudb
```

## 🏗️ Active Record

```java
@MongoEntity(collectionName = "usuarios")
public class Usuario extends PanacheMongoEntity {
    public String nome;
    public String email;
    public int idade;
    public List<String> tags = new ArrayList<>();
    
    // Queries
    public static Usuario findByEmail(String email) {
        return find("email", email).firstResult();
    }
    
    public static List<Usuario> findByTag(String tag) {
        return find("tags", tag).list();
    }
}

// Uso
Usuario user = new Usuario();
user.nome = "João";
user.email = "joao@email.com";
user.persist();

Usuario porId = Usuario.findById(user.id);
List<Usuario> todos = Usuario.listAll();
```

## 🔧 Repository Pattern

```java
@MongoEntity
public class Produto {
    @BsonId
    @BsonRepresentation(BsonType.OBJECT_ID)
    public String id;
    public String nome;
    public BigDecimal preco;
    public String categoria;
}

@ApplicationScoped
public class ProdutoRepository implements PanacheMongoRepository<Produto> {
    
    public List<Produto> findByCategoria(String categoria) {
        return find("categoria", categoria).list();
    }
    
    public List<Produto> findByPrecoMenorQue(BigDecimal preco) {
        return find("{'preco': {$lt: ?1}}", preco).list();
    }
    
    public long countByCategoria(String categoria) {
        return count("categoria", categoria);
    }
}
```

## 🔍 Queries Avançadas

```java
// MongoDB query syntax
List<Usuario> maiores = Usuario.find(
    "{'idade': {$gt: 18}}").list();

// Com sort
List<Usuario> ordenados = Usuario.find(
    "{'ativo': true}", 
    new FindOptions().sort(new Document("nome", 1))).list();

// Com paginação
PanacheQuery<Usuario> query = Usuario.find("{'tags': 'java'}");
List<Usuario> pagina = query.page(Page.ofSize(10)).list();

// Projeção
public record UsuarioResumo(String nome, String email) { }
List<UsuarioResumo> resumos = Usuario.find("{'ativo': true}")
    .project(UsuarioResumo.class)
    .list();

// Aggregation
Multi<Document> pipeline = Usuario.getCollection()
    .aggregate(List.of(
        Aggregates.match(Filters.eq("ativo", true)),
        Aggregates.group("$cidade", Accumulators.sum("total", 1)),
        Aggregates.sort(new Document("total", -1))
    ));
```

## 🔄 Reactive MongoDB

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-mongodb-panache</artifactId>
</dependency>
```

```java
@MongoEntity
public class Evento extends PanacheMongoEntity {
    public String tipo;
    public Instant criadoEm;
    public Map<String, Object> dados;
}

// Reactive
Uni<Evento> evento = Evento.findById(id);
Multi<Evento> todos = Evento.listAll();

@WithTransaction
Uni<Evento> salvar(Evento evento) {
    return evento.persist();
}

// Streams
Evento.find("{'tipo': 'click'}")
    .stream()
    .subscribe(evento -> processar(evento));
```

## 📊 Índices

```java
@MongoEntity
@Indexes({
    @Index(fields = @Field("email"), options = @IndexOptions(unique = true)),
    @Index(fields = @Field("nome")),
    @Index(fields = { @Field("cidade"), @Field("estado") })
})
public class Usuario extends PanacheMongoEntity {
    public String nome;
    public String email;
    public String cidade;
    public String estado;
}
```

## 🎯 Boas Práticas

- Use `@BsonId` para custom IDs
- Prefira Repository para testabilidade
- Índices para queries frequentes
- Evite queries sem índices (collection scan)
- Use projeções para evitar documentos completos
- MongoDB Panache é mais flexível que JPA (schema-less)

## 🔗 Relacionado

- [[01 - Hibernate ORM com Panache]]
- [[00 - Persistencia MOC]]
