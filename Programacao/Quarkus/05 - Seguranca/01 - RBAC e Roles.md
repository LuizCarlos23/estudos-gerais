# RBAC e Roles

> [[00 - Segurança MOC]] | [[01 - RESTEasy Reactive]]

## 📖 Role-Based Access Control

Controle de acesso baseado em **papéis**.

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-elytron-security-properties-file</artifactId>
</dependency>
```

## 🔧 Configuração Simples

```properties
# application.properties
quarkus.security.users.embedded.enabled=true
quarkus.security.users.embedded.plain-text=true
quarkus.security.users.embedded.users.admin=admin123
quarkus.security.users.embedded.users.user=user123
quarkus.security.users.embedded.roles.admin=admin
quarkus.security.users.embedded.roles.user=user
```

## 📝 Uso em Endpoints

```java
@Path("/admin")
public class AdminResource {
    
    // Requer autenticação
    @GET
    @Authenticated
    public String adminArea() {
        return "Área admin";
    }
    
    // Requer role específica
    @GET
    @Path("/users")
    @RolesAllowed("admin")
    public List<Usuario> listUsers() {
        return Usuario.listAll();
    }
    
    // Múltiplas roles
    @DELETE
    @Path("/{id}")
    @RolesAllowed({"admin", "manager"})
    public void deleteUser(@PathParam Long id) {
        Usuario.deleteById(id);
    }
    
    // Qualquer autenticado
    @GET
    @Path("/profile")
    @RolesAllowed("**")
    public String profile() {
        return "Perfil";
    }
    
    // Permitir anônimo
    @GET
    @Path("/public")
    @PermitAll
    public String publicArea() {
        return "Público";
    }
    
    // Negar todos
    @GET
    @Path("/disabled")
    @DenyAll
    public String disabled() {
        return "Nunca acessível";
    }
}
```

## 🔍 Acessando Usuário Atual

```java
@Path("/me")
public class MeResource {
    
    @Inject
    SecurityIdentity identity;
    
    @GET
    @Authenticated
    public Map<String, Object> me() {
        return Map.of(
            "username", identity.getPrincipal().getName(),
            "roles", identity.getRoles(),
            "attributes", identity.getAttributes()
        );
    }
    
    // Via Context
    @GET
    @Path("/context")
    @Authenticated
    public String viaContext(@Context SecurityContext ctx) {
        return ctx.getUserPrincipal().getName();
    }
}
```

## 🎯 Boas Práticas

- Use `@RolesAllowed` em todos endpoints sensíveis
- Não hardcode credentials
- Use providers externos (Keycloak) em produção
- Log de autenticação para auditoria
- Principle of Least Privilege

## 🔗 Relacionado

- [[00 - Segurança MOC]]
- [[02 - JWT e OIDC]]
