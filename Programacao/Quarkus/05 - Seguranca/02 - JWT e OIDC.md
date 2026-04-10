# JWT e OIDC

> [[01 - RBAC e Roles]] | [[00 - Segurança MOC]]

## 📖 JWT (JSON Web Token)

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-jwt</artifactId>
</dependency>
```

```properties
# application.properties
mp.jwt.verify.publickey.location=publicKey.pem
mp.jwt.verify.issuer=https://meu-auth.com
smallrye.jwt.path.claims=roles
```

## 🔧 Endpoint com JWT

```java
@Path("/protected")
public class ProtectedResource {
    
    @Inject
    JsonWebToken jwt;
    
    @GET
    @RolesAllowed("user")
    public String protectedEndpoint() {
        return "Hello " + jwt.getName() + 
               ", roles: " + jwt.getGroups();
    }
    
    @GET
    @Path("/claims")
    @RolesAllowed("admin")
    public Map<String, Object> getClaims() {
        Map<String, Object> claims = new HashMap<>();
        for (String name : jwt.getClaimNames()) {
            claims.put(name, jwt.getClaim(name));
        }
        return claims;
    }
}
```

### Gerando JWT

```java
@ApplicationScoped
public class TokenGenerator {
    
    @Inject
    JwtClaimsBuilder claimsBuilder;
    
    public String generateToken(String username, Set<String> roles) {
        return Jwt.upn(username)
            .groups(roles)
            .issuer("meu-app")
            .expiresIn(Duration.ofHours(1))
            .sign();
    }
}
```

## 🌐 OIDC (OpenID Connect)

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-oidc</artifactId>
</dependency>
```

```properties
# Keycloak
quarkus.oidc.auth-server-url=http://localhost:8180/realms/myrealm
quarkus.oidc.client-id=myapp
quarkus.oidc.credentials.secret=secret123
quarkus.oidc.application-type=service
```

## 🔄 Fluxo Code (Web App)

```properties
# Web app com login
quarkus.oidc.application-type=web-app
quarkus.http.auth.permission.authenticated.paths=/*
quarkus.http.auth.permission.authenticated.policy=authenticated
quarkus.oidc.authentication.java-script-auto-redirect=false
```

```java
@Path("/web")
public class WebResource {
    
    @Inject
    SecurityIdentity identity;
    
    @GET
    public String home() {
        return "Hello " + identity.getPrincipal().getName();
    }
    
    @GET
    @Path("/logout")
    public Response logout(@Context HttpRequest request) {
        // OIDC logout
        return Response.seeOther(URI.create("/")).build();
    }
}
```

## 🎯 Boas Práticas

- Use OIDC para produção (Keycloak, Auth0)
- JWT para service-to-service
- Sempre valide issuer e expiry
- Use HTTPS em produção
- Rotate keys periodicamente
- Não armazene dados sensíveis no JWT

## 🔗 Relacionado

- [[01 - RBAC e Roles]]
- [[00 - Segurança MOC]]
