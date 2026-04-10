# RESTEasy Reactive

> [[00 - REST e APIs MOC]] | [[02 - Configuration]]

## 📖 O que é RESTEasy Reactive?

Stack REST **reativo** do Quarkus, baseado em **Vert.x**.

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-resteasy-reactive</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-resteasy-reactive-jackson</artifactId>
</dependency>
```

## 📝 Endpoints Básicos

```java
@Path("/usuarios")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public class UsuarioResource {
    
    @Inject
    UsuarioService service;
    
    @GET
    public Response listar() {
        List<Usuario> usuarios = service.listarTodos();
        return Response.ok(usuarios).build();
    }
    
    @GET
    @Path("/{id}")
    public Response buscar(@PathParam Long id) {
        return service.buscar(id)
            .map(u -> Response.ok(u).build())
            .orElse(Response.status(NOT_FOUND).build());
    }
    
    @POST
    @Transactional
    public Response criar(Usuario usuario) {
        Usuario salvo = service.salvar(usuario);
        return Response.status(CREATED).entity(salvo).build();
    }
    
    @PUT
    @Path("/{id}")
    @Transactional
    public Response atualizar(@PathParam Long id, Usuario usuario) {
        return service.buscar(id)
            .map(existing -> {
                existing.nome = usuario.nome;
                existing.email = usuario.email;
                existing.persist();
                return Response.ok(existing).build();
            })
            .orElse(Response.status(NOT_FOUND).build());
    }
    
    @DELETE
    @Path("/{id}")
    @Transactional
    public Response deletar(@PathParam Long id) {
        Usuario.deleteById(id);
        return Response.noContent().build();
    }
}
```

## 🔄 Reactive com Mutiny

```java
@Path("/usuarios")
@Produces(MediaType.APPLICATION_JSON)
public class UsuarioReactiveResource {
    
    @Inject
    UsuarioReactiveService service;
    
    @GET
    public Multi<Usuario> listar() {
        return service.listarTodos();  // Multi<Usuario>
    }
    
    @GET
    @Path("/{id}")
    public Uni<Response> buscar(@PathParam Long id) {
        return service.buscar(id)
            .onItem().ifNotNull()
                .transform(u -> Response.ok(u).build())
            .onItem().ifNull()
                .continueWith(Response.status(NOT_FOUND).build());
    }
    
    @POST
    public Uni<Response> criar(Usuario usuario) {
        return service.salvar(usuario)
            .onItem().transform(u -> 
                Response.status(CREATED).entity(u).build());
    }
}
```

## 📋 Parâmetros

```java
@Path("/api")
public class ParamResource {
    
    // Path
    @GET
    @Path("/users/{id}")
    public String byId(@PathParam Long id) { return ""; }
    
    // Query
    @GET
    @Path("/search")
    public List<Usuario> search(
        @QueryParam String nome,
        @QueryParam @DefaultValue("0") int page,
        @QueryParam @DefaultValue("20") int size
    ) { return List.of(); }
    
    // Header
    @GET
    @Path("/me")
    public String me(@HeaderParam("Authorization") String token) { return ""; }
    
    // Cookie
    @GET
    @Path("/pref")
    public String pref(@CookieParam("theme") String theme) { return ""; }
    
    // Matrix
    @GET
    @Path("/cars/{color}")
    public String cars(@MatrixParam List<String> color) { return ""; }
    
    // Bean params
    @GET
    @Path("/filter")
    public List<Usuario> filter(@BeanParam UsuarioFilter filter) { return List.of(); }
    
    public static class UsuarioFilter {
        @QueryParam String nome;
        @QueryParam int page = 0;
        @QueryParam int size = 20;
    }
}
```

## 📦 Request/Response

```java
// Response builder
@GET
public Response fullResponse() {
    return Response.ok(body)
        .header("X-Custom", "value")
        .cookie(NewCookie("session", "abc123"))
        .lastModified(new Date())
        .tag("etag123")
        .build();
}

// Acesso ao Request
@Context
HttpRequest request;

@GET
public String getInfo() {
    String header = request.getHeader("Content-Type");
    String method = request.getMethod();
    return method + " - " + header;
}
```

## ⚡ Filters e Interceptors

```java
// Request Filter
@Provider
@PreMatching
public class LoggingFilter implements ContainerRequestFilter {
    @Override
    public void filter(ContainerRequestContext ctx) {
        System.out.println(ctx.getMethod() + " " + ctx.getUriInfo().getPath());
    }
}

// Response Filter
@Provider
public class CorsFilter implements ContainerResponseFilter {
    @Override
    public void filter(ContainerRequestContext req, ContainerResponseContext res) {
        res.getHeaders().add("Access-Control-Allow-Origin", "*");
    }
}

// Reader/Writer Interceptor
@Provider
public class GzipWriterInterceptor implements WriterInterceptor {
    @Override
    public void aroundWriteTo(WriterInterceptorContext ctx) {
        ctx.getHeaders().add("Content-Encoding", "gzip");
        ctx.proceed();
    }
}
```

## 🎯 Exception Mapping

```java
@Provider
public class NotFoundExceptionMapper implements ExceptionMapper<NotFoundException> {
    @Override
    public Response toResponse(NotFoundException e) {
        return Response.status(NOT_FOUND)
            .entity(new ErrorResponse(e.getMessage()))
            .build();
    }
}

// Global
@Provider
public class GlobalExceptionMapper implements ExceptionMapper<Throwable> {
    @Override
    public Response toResponse(Throwable e) {
        return Response.status(INTERNAL_SERVER_ERROR)
            .entity(new ErrorResponse("Erro interno"))
            .build();
    }
}
```

## 🎯 Boas Práticas

- Use **Reactive** para alta concorrência
- **Blocking** para simplicidade
- Sempre valide input
- Use `@Transactional` em writes
- Versione API: `/api/v1/usuarios`
- Use `Response` para controle fino
- Exception Mappers para erros consistentes

## 🔗 Relacionado

- [[00 - REST e APIs MOC]]
- [[02 - OpenAPI e Swagger]]
