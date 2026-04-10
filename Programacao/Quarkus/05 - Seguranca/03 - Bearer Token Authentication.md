# Bearer Token Authentication

> [[02 - JWT e OIDC]] | [[00 - Segurança MOC]]

## 📖 Bearer Token

Autenticação via **token** no header Authorization.

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

## 🔧 Setup

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-jwt</artifactId>
</dependency>
```

```properties
# Configurar chave pública
mp.jwt.verify.publickey.location=META-INF/resources/publicKey.pem
mp.jwt.verify.issuer=https://meu-auth-server.com
smallrye.jwt.path.claims=groups

# Ou JWKS (produção)
mp.jwt.verify.publickey.location=https://auth.server/.well-known/jwks.json
```

## 📝 Gerando Tokens

```java
@ApplicationScoped
public class TokenService {
    
    @ConfigProperty(name = "jwt.secret")
    String secret;
    
    @ConfigProperty(name = "jwt.issuer", defaultValue = "meu-app")
    String issuer;
    
    public String generateToken(String username, Set<String> roles) {
        return Jwt.upn(username)
            .groups(roles)
            .issuer(issuer)
            .expiresIn(Duration.ofHours(1))
            .sign();
    }
    
    // Login endpoint
    @POST
    @Path("/login")
    @PermitAll
    public Response login(LoginRequest request) {
        Usuario user = Usuario.find("email", request.email()).firstResult();
        
        if (user == null || !BCrypt.checkpw(request.senha(), user.senha)) {
            return Response.status(401).entity("Credenciais inválidas").build();
        }
        
        String token = generateToken(user.email, user.roles);
        return Response.ok(new TokenResponse(token, 3600)).build();
    }
}

public record LoginRequest(String email, String senha) { }
public record TokenResponse(String token, int expiresIn) { }
```

## 🔍 Validando Tokens

```java
@Path("/protected")
public class ProtectedResource {
    
    @Inject
    JsonWebToken jwt;
    
    @Inject
    SecurityIdentity identity;
    
    @GET
    @RolesAllowed("user")
    public String acessar() {
        // Token já validado pelo Quarkus
        String username = jwt.getName();
        Set<String> roles = identity.getRoles();
        
        return "Hello " + username + ", roles: " + roles;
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

## 🔐 Token Refresh

```java
@POST
@Path("/refresh")
@Authenticated
public Response refreshToken() {
    String currentUsername = jwt.getName();
    Set<String> currentRoles = identity.getRoles();
    
    String newToken = generateToken(currentUsername, currentRoles);
    return Response.ok(new TokenResponse(newToken, 3600)).build();
}

// Token com refresh token
public record TokenResponse(String accessToken, String refreshToken, int expiresIn) { }
```

## ⚠️ Segurança

```java
// Rate limiting no login
@POST
@Path("/login")
@PermitAll
@RateLimited(maxRequests = 5, window = 60)  // custom
public Response login(LoginRequest request) {
    // ...
}

// Logging de auth
@ApplicationScoped
public class AuthLogger {
    
    public void logSuccess(String username) {
        LOG.infof("Login sucesso: %s", username);
    }
    
    public void logFailure(String email, String reason) {
        LOG.warnf("Login falha: %s - %s", email, reason);
    }
}

// Logout (blacklist)
@POST
@Path("/logout")
@Authenticated
public Response logout() {
    String jti = jwt.getClaim("jti");
    redis.set("blacklisted:" + jti, "true");
    redis.expire("blacklisted:" + jti, 3600);
    return Response.noContent().build();
}
```

## 🎯 Boas Práticas

- Use JWT com OIDC provider (Keycloak, Auth0)
- Tokens curtos (15min-1h)
- Refresh tokens separados
- Valide issuer, audience, expiry
- HTTPS obrigatório em produção
- Não armazene dados sensíveis no token
- Log de auth para auditoria

## 🔗 Relacionado

- [[02 - JWT e OIDC]]
- [[00 - Segurança MOC]]
