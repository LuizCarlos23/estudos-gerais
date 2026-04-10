# Hibernate Reactive

> [[01 - Hibernate ORM com Panache]] | [[00 - Persistencia MOC]]

## 📖 O que é Hibernate Reactive?

Versão **não-bloqueante** do Hibernate, usa **Mutiny** (Uni/Multi).

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-reactive-panache</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-reactive-pg-client</artifactId>
</dependency>
```

```properties
quarkus.datasource.db-kind=postgresql
quarkus.hibernate-orm.database.generation=update
quarkus.hibernate-orm.log.sql=true
```

## 🔄 Mutiny Integration

```java
// Uni: resultado único (lazy)
Uni<Usuario> user = Usuario.findById(1L);

// Multi: múltiplos resultados (stream)
Multi<Usuario> todos = Usuario.listAll();
```

## 📋 Operações (Reactive Panache)

```java
@Entity
public class Usuario extends PanacheEntity {
    public String nome;
    public String email;
    public int idade;
}

// CREATE
Uni<Usuario> criarUsuario() {
    Usuario user = new Usuario();
    user.nome = "João";
    user.email = "joao@email.com";
    return user.persist();  // Retorna Uni<Usuario>
}

// READ
Uni<Usuario> porId = Usuario.findById(1L);
Uni<Optional<Usuario>> porIdOpt = Usuario.findByIdOptional(1L);
Multi<Usuario> todos = Usuario.listAll();
Uni<Long> total = Usuario.count();

// UPDATE
@WithTransaction
Uni<Usuario> atualizar(Long id, String nome) {
    return Usuario.findById(id)
        .onItem().ifNotNull().transform(user -> {
            user.nome = nome;
            return user;
        });
}

// DELETE
@WithTransaction
Uni<Void> deletar(Long id) {
    return Usuario.deleteById(id);
}
```

## 🔍 Queries Reativas

```java
// PanacheQL reativo
Uni<Usuario> porEmail = Usuario.find("email", "jo@email.com").firstResult();
Multi<Usuario> maiores = Usuario.find("idade > ?1", 18).list();

// Com parâmetros nomeados
Uni<Usuario> user = Usuario.find(
    "email = :email and ativo = :ativo",
    Parameters.with("email", "jo@email.com").and("ativo", true)
).firstResult();

// Stream reativo
Multi<String> nomes = Usuario.find("ativo = true order by nome")
    .map(u -> u.nome);

// Paginação
PanacheQuery<Usuario> query = Usuario.find("ativo = true");
Multi<Usuario> pagina = query.page(Page.ofSize(20)).list();

// Count
Uni<Long> count = Usuario.find("idade > ?1", 18).count();
```

## 🔄 Transações Reativas

```java
@ApplicationScoped
public class UsuarioService {
    
    @WithTransaction
    public Uni<Usuario> criar(String nome, String email) {
        Usuario user = new Usuario(nome, email);
        return user.persist();
    }
    
    @WithTransaction
    public Uni<Void> transferir(Long origemId, Long destinoId, BigDecimal valor) {
        return Usuario.findById(origemId)
            .flatMap(origem -> 
                Usuario.findById(destinoId)
                    .flatMap(destino -> {
                        origem.saldo = origem.saldo.subtract(valor);
                        destino.saldo = destino.saldo.add(valor);
                        return origem.persist()
                            .flatMap(v -> destino.persist())
                            .replaceWithVoid();
                    })
            );
    }
    
    // Com tratamento de erro
    @WithTransaction
    public Uni<Usuario> buscarOuCriar(String email) {
        return Usuario.find("email", email).firstResult()
            .onItem().ifNull().switchTo(() -> {
                Usuario novo = new Usuario();
                novo.email = email;
                return novo.persist();
            });
    }
}
```

## 🆚 Blocking vs Reactive

| Aspecto | Blocking | Reactive |
|---------|----------|----------|
| API | `List<Usuario>` | `Multi<Usuario>` |
| Single | `Usuario` | `Uni<Usuario>` |
| Transação | `@Transactional` | `@WithTransaction` |
| Thread | Thread bloqueada | Event loop |
| Throughput | Menor | Maior |
| Complexidade | Baixa | Média |

## ⚡ Composição Mutiny

```java
// Encadeamento
Usuario.findById(1L)
    .onItem().ifNotNull().transform(user -> user.nome.toUpperCase())
    .onFailure().recoverWithItem("Desconhecido")
    .subscribe().with(nome -> System.out.println(nome));

// Combinar Unis
Uni<Usuario> user = Usuario.findById(1L);
Uni<Pedido> pedido = Pedido.findById(1L);

Uni<Tuple2<Usuario, Pedido>> ambos = Uni.combine()
    .all().unis(user, pedido)
    .combinedWith(Tuples::of);

// Retry
Usuario.findById(1L)
    .onFailure().retry()
    .withBackoff(Duration.ofSeconds(1), Duration.ofSeconds(5))
    .atMost(3);

// Timeout
Usuario.findById(1L)
    .ifNoItem().after(Duration.ofSeconds(5))
    .fail();
```

## 🎯 Quando Usar

### ✅ Use Reactive

- Alta concorrência (muitas requests simultâneas)
- I/O bound (muitas queries de DB)
- APIs que precisam de alto throughput
- Integração com sistemas reativos

### ❌ Não precisa de Reactive

- Aplicações internas simples
- Baixa concorrência
- Time com pouca experiência em reativo
- Complexidade não justifica ganho

## 🎯 Boas Práticas

- Use `@WithTransaction` em métodos que modificam dados
- Evite bloquear em métodos reativos (`.await().indefinitely()`)
- Use `Uni` para single, `Multi` para streams
- Combine com RESTEasy Reactive para stack full reativo
- Use retry/backoff para operações de rede
- Teste com `@QuarkusTest` (funciona igual blocking)

## 🔗 Relacionado

- [[01 - Hibernate ORM com Panache]]
- [[00 - Persistencia MOC]]
