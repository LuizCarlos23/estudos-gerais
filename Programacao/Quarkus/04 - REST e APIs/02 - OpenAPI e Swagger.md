# OpenAPI e Swagger

> [[01 - RESTEasy Reactive]] | [[00 - REST e APIs MOC]]

## 📖 O que é OpenAPI?

Documentação **automática** da sua API com Swagger UI.

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-openapi</artifactId>
</dependency>
```

```properties
quarkus.smallrye-openapi.path=/q/openapi
quarkus.swagger-ui.always-include=true
quarkus.swagger-ui.path=/q/swagger-ui
```

## 📝 Annotations

```java
@Path("/usuarios")
@Tag(name = "Usuarios", description = "Operações com usuários")
public class UsuarioResource {
    
    @Operation(
        summary = "Listar todos os usuários",
        description = "Retorna lista completa de usuários ativos"
    )
    @APIResponse(
        responseCode = "200",
        description = "Lista de usuários",
        content = @Content(
            mediaType = MediaType.APPLICATION_JSON,
            schema = @Schema(implementation = Usuario.class, type = SchemaType.ARRAY)
        )
    )
    @GET
    public List<Usuario> listar() { return Usuario.listAll(); }
    
    @Operation(summary = "Buscar usuário por ID")
    @APIResponse(responseCode = "200", description = "Usuário encontrado")
    @APIResponse(responseCode = "404", description = "Usuário não encontrado")
    @GET
    @Path("/{id}")
    public Response buscar(
        @Parameter(description = "ID do usuário", example = "1", required = true)
        @PathParam Long id
    ) {
        return Usuario.findByIdOptional(id)
            .map(u -> Response.ok(u).build())
            .orElse(Response.status(404).build());
    }
    
    @Operation(summary = "Criar novo usuário")
    @APIResponse(
        responseCode = "201",
        description = "Usuário criado"
    )
    @APIResponse(
        responseCode = "400",
        description = "Dados inválidos"
    )
    @POST
    @Transactional
    public Response criar(
        @RequestBody(
            description = "Dados do usuário",
            required = true,
            content = @Content(schema = @Schema(implementation = Usuario.class))
        )
        Usuario usuario
    ) {
        usuario.persist();
        return Response.status(201).entity(usuario).build();
    }
    
    @Operation(summary = "Atualizar usuário")
    @APIResponse(responseCode = "200", description = "Atualizado")
    @APIResponse(responseCode = "404", description = "Não encontrado")
    @PUT
    @Path("/{id}")
    @Transactional
    public Response atualizar(
        @Parameter(description = "ID", required = true) @PathParam Long id,
        @RequestBody(required = true) Usuario usuario
    ) {
        return Usuario.findById(id)
            .map(u -> {
                u.nome = usuario.nome;
                u.email = usuario.email;
                return Response.ok(u).build();
            })
            .orElse(Response.status(404).build());
    }
    
    @Operation(summary = "Deletar usuário")
    @APIResponse(responseCode = "204", description = "Deletado")
    @APIResponse(responseCode = "404", description = "Não encontrado")
    @DELETE
    @Path("/{id}")
    @Transactional
    public Response deletar(@PathParam Long id) {
        return Usuario.deleteById(id) 
            ? Response.noContent().build()
            : Response.status(404).build();
    }
}
```

## 📋 Schemas

```java
@Schema(description = "Representa um usuário no sistema")
public class Usuario {
    
    @Schema(description = "ID único", example = "1", readOnly = true)
    public Long id;
    
    @Schema(description = "Nome completo", example = "João Silva", required = true)
    @NotBlank
    public String nome;
    
    @Schema(description = "Email", example = "joao@email.com", required = true)
    @Email
    public String email;
    
    @Schema(description = "Idade", example = "25", minimum = "0", maximum = "150")
    public int idade;
    
    @Schema(description = "Status ativo", readOnly = true)
    public boolean ativo = true;
    
    @Schema(description = "Data de criação", readOnly = true)
    public LocalDateTime criadoEm;
}

// DTOs separados para request/response
@Schema(description = "Request para criar usuário")
public record CriarUsuarioRequest(
    @Schema(description = "Nome", example = "João") @NotBlank String nome,
    @Schema(description = "Email", example = "joao@email.com") @Email String email,
    @Schema(description = "Idade", example = "25") @Min(0) @Max(150) int idade
) { }

@Schema(description = "Response de usuário")
public record UsuarioResponse(
    @Schema(example = "1") Long id,
    @Schema(example = "João") String nome,
    @Schema(example = "joao@email.com") String email,
    @Schema(example = "25") int idade,
    @Schema(description = "Criado em") LocalDateTime criadoEm
) { }
```

## 🔧 Configuração

```properties
# OpenAPI info
quarkus.smallrye-openapi.info-title=API de Usuários
quarkus.smallrye-openapi.info-version=1.0.0
quarkus.smallrye-openapi.info-description=API para gerenciamento de usuários
quarkus.smallrye-openapi.info-contact-name=Time de Dev
quarkus.smallrye-openapi.info-contact-email=dev@email.com
quarkus.smallrye-openapi.info-license-name=MIT

# Security scheme
quarkus.smallrye-openapi.security-scheme=jwt
quarkus.smallrye-openapi.security-scheme-name=JWT Bearer

# Servers
quarkus.smallrye-openapi.servers=https://api.meuapp.com
quarkus.smallrye-openapi.servers-dev=http://localhost:8080
```

## 🔐 Security Schema

```java
@SecurityScheme(
    securitySchemeName = "jwt-auth",
    type = SecuritySchemeType.HTTP,
    scheme = "bearer",
    bearerFormat = "JWT"
)
@Path("/usuarios")
public class UsuarioResource {
    
    @SecurityRequirement(name = "jwt-auth")
    @GET
    @RolesAllowed("admin")
    public List<Usuario> listar() { return Usuario.listAll(); }
}
```

## 📄 Exportar Spec

```bash
# JSON
curl http://localhost:8080/q/openapi > openapi.json

# YAML
curl http://localhost:8080/q/openapi > openapi.yaml

# Gerar client de outro language
openapi-generator generate -i openapi.yaml -g typescript-angular -o client/
```

## 🎯 Boas Práticas

- Documente todos os endpoints
- Use `@Schema` em DTOs, não entidades JPA
- Versione a API no path: `/api/v1/`
- Use `@Tag` para agrupar recursos
- Mantenha examples atualizados
- Gere client a partir do spec

## 🔗 Relacionado

- [[01 - RESTEasy Reactive]]
- [[03 - REST Client]]
