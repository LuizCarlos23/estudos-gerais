# Hibernate ORM com Panache

> [[00 - Persistencia MOC]] | [[02 - Configuration]]

## 📖 O que é Panache?

Panache simplifica **Hibernate ORM** no Quarkus, reduzindo boilerplate de JPA.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm-panache</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
```

```properties
# application.properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=quarkus
quarkus.datasource.password=quarkus
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb

quarkus.hibernate-orm.database.generation=update
quarkus.hibernate-orm.log.sql=true
```

## 🏗️ Active Record Pattern

A entidade **é** o repositório.

```java
@Entity
public class Usuario extends PanacheEntity {
    
    public String nome;
    public String email;
    public int idade;
    
    // Queries customizadas
    public static Usuario findByEmail(String email) {
        return find("email", email).firstResult();
    }
    
    public static List<Usuario> findMaioresDe(int idade) {
        return find("idade > ?1 order by nome", idade).list();
    }
    
    public static List<Usuario> findAtivos() {
        return find("ativo = true order by nome").list();
    }
    
    // Campos comuns
    public boolean ativo = true;
}

// ID herdado de PanacheEntity (Long id)
```

### PanacheEntityBase vs PanacheEntity

```java
// PanacheEntity: usa Long id auto-generated
public class Usuario extends PanacheEntity { }

// PanacheEntityBase: você define o ID
public class Produto extends PanacheEntityBase {
    @Id
    public String sku;  // ID customizado
}
```

## 🔧 Repository Pattern

Separa entidade e repositório.

```java
@Entity
public class Usuario {
    @Id @GeneratedValue
    public Long id;
    public String nome;
    public String email;
    public int idade;
    public boolean ativo = true;
}

@ApplicationScoped
public class UsuarioRepository implements PanacheRepository<Usuario> {
    
    public Usuario findByEmail(String email) {
        return find("email", email).firstResult();
    }
    
    public List<Usuario> findMaioresDe(int idade) {
        return find("idade > ?1", idade).list();
    }
    
    public List<Usuario> findAtivosOrdenados() {
        return find("ativo = true order by nome").list();
    }
}
```

## 📋 Operações CRUD

```java
// CREATE
Usuario user = new Usuario();
user.nome = "João";
user.email = "joao@email.com";
user.idade = 25;
user.persist();  // ou usuarioRepository.persist(user)

// Ou com builder pattern
var user = Usuario.builder()
    .nome("João")
    .email("joao@email.com")
    .idade(25)
    .build();
user.persist();

// READ
Usuario porId = Usuario.findById(1L);
Usuario porId = Usuario.findByIdOptional(1L).orElseThrow();
List<Usuario> todos = Usuario.listAll();
long total = Usuario.count();

// UPDATE
Usuario user = Usuario.findById(1L);
user.nome = "João Silva";
user.persist();  // merge automático em transação

// DELETE
Usuario user = Usuario.findById(1L);
user.delete();  // ou Usuario.deleteById(1L)
Usuario.delete("idade < ?", 18);
```

## 🔍 Queries

### PanacheQL

```java
// Posicional
Usuario.find("nome = ?1", "João").list();
Usuario.find("idade > ?1 and ativo = ?2", 18, true).list();

// Nomeado
Usuario.find("nome = :nome", Parameters.with("nome", "João")).list();
Usuario.find("idade > :idade and ativo = :ativo", 
    Parameters.with("idade", 18).and("ativo", true)).list();

// Map shortcut
Usuario.find("nome = :nome and idade > :idade", 
    Map.of("nome", "João", "idade", 18)).list();

// Stream (mais eficiente para muitos resultados)
try (Stream<Usuario> stream = Usuario.find("ativo = true").stream()) {
    stream.filter(u -> u.idade > 25)
        .map(Usuario::getNome)
        .forEach(System.out::println);
}

// First/Single
Usuario primeiro = Usuario.find("ativo = true").firstResult();
Usuario unico = Usuario.find("email = ?", email).singleResult();
```

### Paginação

```java
PanacheQuery<Usuario> query = Usuario.find("ativo = true order by nome");
PanacheQuery<Usuario> page = query.page(Page.ofSize(20));

List<Usuario> pagina1 = page.list();
List<Usuario> pagina2 = page.nextPage().list();
List<Usuario> pagina3 = page.page(Page.of(3, 20)).list();

// Info
page.pageCount();        // Total de páginas
page.count();            // Total de registros
page.hasNext();          // Tem próxima?
```

### Projeções

```java
// DTO projection
public record UsuarioDTO(String nome, String email) { }

List<UsuarioDTO> dtos = Usuario.find("ativo = true")
    .project(UsuarioDTO.class)
    .list();
```

## 🔄 Transações

```java
@ApplicationScoped
public class UsuarioService {
    
    @Transactional
    public void criarUsuario(String nome, String email) {
        Usuario user = new Usuario(nome, email);
        user.persist();
        // Commit automático no fim do método
    }
    
    @Transactional
    public void transferir(Long origemId, Long destinoId, BigDecimal valor) {
        Usuario origem = Usuario.findById(origemId);
        Usuario destino = Usuario.findById(destinoId);
        
        origem.saldo = origem.saldo.subtract(valor);
        destino.saldo = destino.saldo.add(valor);
        
        origem.persist();
        destino.persist();
        // Se exception → rollback automático
    }
    
    @Transactional(dontRollbackOn = NegocioException.class)
    public void operacaoComExcecaoEsperada() {
        // Não faz rollback para NegocioException
    }
}
```

## 🔗 Relacionamentos

```java
@Entity
public class Pedido extends PanacheEntity {
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "usuario_id")
    public Usuario usuario;
    
    @OneToMany(mappedBy = "pedido", cascade = CascadeType.ALL, orphanRemoval = true)
    public List<ItemPedido> itens = new ArrayList<>();
    
    public LocalDateTime data = LocalDateTime.now();
    public BigDecimal total;
}

@Entity
public class ItemPedido extends PanacheEntity {
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "pedido_id")
    public Pedido pedido;
    
    public String produto;
    public int quantidade;
    public BigDecimal preco;
}

// Uso
Pedido pedido = new Pedido();
pedido.usuario = Usuario.findById(1L);

ItemPedido item = new ItemPedido();
item.produto = "Teclado";
item.quantidade = 1;
item.preco = new BigDecimal("150");
item.pedido = pedido;

pedido.itens.add(item);
pedido.persist();  // Cascade persiste itens também
```

## ⚡ Dicas de Performance

```java
// ✅ Use stream para grandes resultados
try (var stream = Usuario.find("ativo = true").stream()) {
    stream.forEach(this::processar);
}

// ✅ Use fetch = LAZY em relacionamentos
@ManyToOne(fetch = FetchType.LAZY)
public Usuario usuario;

// ✅ Use @Transactional apenas quando necessário
// Evite em métodos de leitura

// ✅ Use projections para evitar entidades completas
List<UsuarioDTO> dtos = Usuario.find("ativo = true")
    .project(UsuarioDTO.class)
    .list();

// ❌ Não use N+1
for (Usuario u : Usuario.listAll()) {
    System.out.println(u.pedido.nome);  // Query por pedido!
}

// ✅ Use JOIN FETCH
List<Usuario> usuarios = Usuario.find(
    "select distinct u from Usuario u join fetch u.pedidos").list();
```

## 🎯 Boas Práticas

- Prefira **Repository Pattern** para testabilidade
- Use **Active Record** para prototipagem rápida
- Sempre use `@Transactional` em writes
- Use `@Transactional` com `dontRollbackOn` para exceções de negócio
- Stream para grandes volumes de dados
- Projection para evitar carregar entidade completa
- Lazy loading em relacionamentos
- Evite N+1 queries

## 🔗 Relacionado

- [[00 - Persistencia MOC]]
- [[02 - Hibernate Reactive]]
- [[03 - Flyway e Migrações]]
