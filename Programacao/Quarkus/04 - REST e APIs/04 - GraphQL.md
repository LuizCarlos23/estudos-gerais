# GraphQL

> [[01 - RESTEasy Reactive]] | [[00 - REST e APIs MOC]]

## 📖 O que é GraphQL no Quarkus?

Alternative ao REST com **queries flexíveis**.

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-graphql</artifactId>
</dependency>
```

```properties
quarkus.smallrye-graphql.ui.enable=true
quarkus.smallrye-graphql.ui.always-include=true
```

Acesse: `http://localhost:8080/q/graphql-ui/`

## 📝 Schema e Queries

```java
@Query("usuario")
@Description("Busca um usuário pelo ID")
public Usuario getUsuario(Long id) {
    return Usuario.findById(id);
}

@Query("usuarios")
@Description("Lista todos os usuários")
public List<Usuario> getUsuarios() {
    return Usuario.listAll();
}

@Query("usuariosPorIdade")
@Description("Busca usuários maiores que uma idade")
public List<Usuario> getUsuariosPorIdade(@Name("idadeMinima") int idade) {
    return Usuario.find("idade > ?1", idade).list();
}

@Mutation("criarUsuario")
@Description("Cria um novo usuário")
@Transactional
public Usuario criarUsuario(UsuarioInput input) {
    Usuario user = new Usuario();
    user.nome = input.nome;
    user.email = input.email;
    user.idade = input.idade;
    user.persist();
    return user;
}

@Mutation("atualizarUsuario")
@Transactional
public Usuario atualizarUsuario(Long id, UsuarioInput input) {
    Usuario user = Usuario.findById(id);
    if (user == null) {
        throw new NotFoundException("Usuário não encontrado");
    }
    user.nome = input.nome;
    user.email = input.email;
    user.idade = input.idade;
    return user;
}

@Mutation("deletarUsuario")
@Transactional
public Boolean deletarUsuario(Long id) {
    return Usuario.deleteById(id);
}

// Input type
public record UsuarioInput(
    String nome,
    String email,
    int idade
) { }
```

## 📋 Entity com Annotations

```java
@Entity
@Type("Usuario")
@Description("Representa um usuário no sistema")
public class Usuario extends PanacheEntity {
    
    @Id
    @GeneratedValue
    @ID
    public Long id;
    
    @Column(nullable = false)
    @NonNull
    public String nome;
    
    @Column(unique = true, nullable = false)
    @Email
    public String email;
    
    public int idade;
    
    @ManyToOne
    @Description("Endereço do usuário")
    public Endereco endereco;
    
    @OneToMany(mappedBy = "usuario")
    @Description("Pedidos do usuário")
    public List<Pedido> pedidos;
    
    // Ignorar campo
    @Ignore
    public String senha;
}

@Entity
public class Endereco extends PanacheEntity {
    public String rua;
    public String cidade;
    public String estado;
    public String cep;
}
```

## 🔍 Queries Complexas

```graphql
# Query no GraphQL UI
query {
  usuario(id: 1) {
    id
    nome
    email
    endereco {
      cidade
      estado
    }
    pedidos {
      id
      total
      status
    }
  }
}

# Com filtro
query {
  usuariosPorIdade(idadeMinima: 18) {
    id
    nome
    idade
  }
}

# Mutation
mutation {
  criarUsuario(input: {
    nome: "João"
    email: "joao@email.com"
    idade: 25
  }) {
    id
    nome
    email
  }
}
```

## ⚡ Subscriptions

```java
@Subscription
@Description("Recebe notificações quando um novo pedido é criado")
public Multi<Pedido> novosPedidos() {
    return PedidoReactive.listAll();
}

// Ou com eventos
@Inject
@Channel("novos-pedidos")
Multi<Pedido> channel;

@Subscription
public Multi<Pedido> pedidosEmTempoReal() {
    return channel;
}
```

## 🎯 Boas Práticas

- Use GraphQL quando clients precisem de flexibilidade
- REST para APIs simples e bem definidas
- Use `@Ignore` para campos sensíveis
- Documente queries com `@Description`
- Valide inputs com Bean Validation
- Monitore query complexity

## 🔗 Relacionado

- [[01 - RESTEasy Reactive]]
- [[00 - REST e APIs MOC]]
