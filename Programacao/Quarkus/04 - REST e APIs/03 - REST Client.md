# REST Client

> [[01 - RESTEasy Reactive]] | [[00 - REST e APIs MOC]]

## 📖 O que é REST Client?

Client **type-safe** para chamar APIs REST externas.

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest-client-reactive</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest-client-reactive-jackson</artifactId>
</dependency>
```

## 📝 Definindo o Client

```java
@Path("/api")
@RegisterRestClient(configKey = "usuarios-api")
public interface UsuariosClient {
    
    @GET
    @Path("/usuarios")
    @Produces(MediaType.APPLICATION_JSON)
    List<Usuario> listar();
    
    @GET
    @Path("/usuarios/{id}")
    @Produces(MediaType.APPLICATION_JSON)
    Usuario buscar(@PathParam Long id);
    
    @POST
    @Path("/usuarios")
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    Usuario criar(Usuario usuario);
    
    @PUT
    @Path("/usuarios/{id}")
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    Usuario atualizar(@PathParam Long id, Usuario usuario);
    
    @DELETE
    @Path("/usuarios/{id}")
    Response deletar(@PathParam Long id);
}
```

## 🔧 Configuração

```properties
# application.properties
quarkus.rest-client.usuarios-api.url=https://api.externo.com
quarkus.rest-client.usuarios-api.scope=javax.inject.Singleton
quarkus.rest-client.usuarios-api.connect-timeout=5000
quarkus.rest-client.usuarios-api.read-timeout=10000

# Profile-specific
%dev.quarkus.rest-client.usuarios-api.url=http://localhost:8081
%test.quarkus.rest-client.usuarios-api.url=http://localhost:9999
```

## 🔍 Headers Dinâmicos

```java
@Path("/api")
@RegisterRestClient(configKey = "pagamentos-api")
@RegisterClientHeaders
public interface PagamentosClient {
    
    @GET
    @Path("/pedidos")
    List<Pedido> listar(@HeaderParam("Authorization") String token);
    
    @POST
    @Path("/pedidos")
    Pedido criar(Pedido pedido, @HeaderParam("X-Request-ID") String requestId);
}

// Headers provider customizado
@Provider
@RegisterProvider
public class AuthHeaderFactory implements ClientHeadersFactory {
    
    @Override
    public MultivaluedMap<String, String> update(
            MultivaluedMap<String, String> incoming,
            MultivaluedMap<String, String> outgoing) {
        
        String token = getToken();  // lógica de auth
        outgoing.add("Authorization", "Bearer " + token);
        return outgoing;
    }
}
```

## ⚡ Filtros e Interceptors

```java
// Request Filter
@Provider
public class LoggingClientFilter implements ClientRequestFilter {
    
    private static final Logger LOG = Logger.getLogger(LoggingClientFilter.class);
    
    @Override
    public void filter(ClientRequestContext ctx) {
        LOG.infof("Calling %s %s", ctx.getMethod(), ctx.getUri());
    }
}

// Response Filter
@Provider
public class ErrorClientFilter implements ClientResponseFilter {
    
    @Override
    public void filter(ClientRequestContext req, ClientResponseContext res) {
        if (res.getStatus() >= 400) {
            String body = res.getEntityStream().toString();
            throw new RemoteServiceException(res.getStatus(), body);
        }
    }
}

// Registrar
@RegisterRestClient(configKey = "pedidos-api")
@RegisterProvider(LoggingClientFilter.class)
@RegisterProvider(ErrorClientFilter.class)
public interface PedidosClient {
    // ...
}
```

## 🔄 Reactive Client

```java
@Path("/api")
@RegisterRestClient(configKey = "noticias-api")
public interface NoticiasClientReactive {
    
    @GET
    @Path("/noticias")
    Uni<List<Noticia>> listar();
    
    @GET
    @Path("/noticias/{id}")
    Uni<Noticia> buscar(@PathParam Long id);
    
    @GET
    @Path("/noticias/feed")
    Multi<Noticia> feedEmTempoReal();
}

// Uso
@ApplicationScoped
public class NoticiasService {
    
    @Inject
    @RestClient
    NoticiasClientReactive client;
    
    public Uni<String> getUltimaNoticia() {
        return client.listar()
            .map(list -> list.get(0))
            .map(n -> n.titulo);
    }
}
```

## 🔐 Client com OIDC

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-oidc-client</artifactId>
</dependency>
```

```properties
quarkus.oidc-client.auth-server-url=https://auth.server/realms/myrealm
quarkus.oidc-client.client-id=myapp
quarkus.oidc-client.credentials.client-secret=secret
quarkus.oidc-client.grant.type=client-credentials

# Associar ao REST client
quarkus.rest-client.pedidos-api.provider.auth-scope=client
```

## 🎯 Boas Práticas

- Use `configKey` para múltiplos clients
- Sempre configure timeouts
- Use `@RegisterProvider` para filtros
- Separe clients por profile (%dev, %test)
- Use Reactive para alta concorrência
- Mock em testes com WireMock
- Trate erros remotos com `ClientResponseFilter`

## 🔗 Relacionado

- [[01 - RESTEasy Reactive]]
- [[00 - REST e APIs MOC]]
