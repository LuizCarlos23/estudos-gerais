# Configuration no Quarkus

> 💻 [[00 - Quarkus Core MOC]] | [[00 - Quarkus MOC]]

O sistema de configuração do Quarkus é baseado em **Eclipse MicroProfile Config** com extensões próprias. Suporta múltiplas fontes de configuração com precedência clara, perfis por ambiente e validação type-safe.

## @ConfigProperty - Injeção Simples

A forma mais básica de acessar configuração no Quarkus.

```java
package com.example.config;

import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.config.inject.ConfigProperty;

@ApplicationScoped
public class NotificacaoConfig {

    @ConfigProperty(name = "app.notificacao.email.enabled")
    boolean emailEnabled; // Injetado diretamente

    @ConfigProperty(name = "app.notificacao.email.from")
    String emailFrom;

    @ConfigProperty(name = "app.notificacao.max.retries")
    int maxRetries;

    @ConfigProperty(name = "app.notificacao.timeout.seconds", defaultValue = "30")
    int timeoutSeconds; // Valor default se propriedade não existir

    // Optional - não falha se a propriedade não existir
    @ConfigProperty(name = "app.notificacao.sms.provider")
    java.util.Optional<String> smsProvider;

    // Optional com defaultValue
    @ConfigProperty(name = "app.notificacao.batch.size", defaultValue = "100")
    int batchSize;
}
```

### Tipos Suportados

```java
package com.example.config;

import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.config.inject.ConfigProperty;
import java.time.Duration;
import java.time.LocalDateTime;
import java.nio.file.Path;
import java.math.BigDecimal;
import java.util.List;
import java.util.Set;
import java.util.Optional;

@ApplicationScoped
public class TiposConfig {

    // Primitivos e wrappers
    @ConfigProperty(name = "app.inteiro")
    int inteiro;

    @ConfigProperty(name = "app.long")
    long longVal;

    @ConfigProperty(name = "app.double")
    double doubleVal;

    @ConfigProperty(name = "app.boolean")
    boolean bool;

    // Strings
    @ConfigProperty(name = "app.string")
    String string;

    // Coleções (separadas por vírgula no properties)
    @ConfigProperty(name = "app.lista.tags")
    List<String> tags; // valor1,valor2,valor3

    @ConfigProperty(name = "app.set.roles")
    Set<String> roles;

    // Temporal
    @ConfigProperty(name = "app.timeout")
    Duration timeout;

    @ConfigProperty(name = "app.data.limite")
    LocalDateTime dataLimite;

    // Numérico
    @ConfigProperty(name = "app.preco")
    BigDecimal preco;

    // Path
    @ConfigProperty(name = "app.caminho.arquivos")
    Path caminhoArquivos;

    // Optional (não falha se não existir)
    @ConfigProperty(name = "app.opcional.feature")
    Optional<Boolean> featureAtiva;
}
```

```properties
# application.properties correspondente
app.inteiro=42
app.long=9999999999
app.double=3.14159
app.boolean=true
app.string=valor exemplo
app.lista.tags=java,quarkus,cloud
app.set.roles=admin,user,viewer
app.timeout=PT30S
app.data.limite=2026-12-31T23:59:59
app.preco=19.99
app.caminho.arquivos=/tmp/arquivos
```

### Valores com DefaultValue

```java
@ConfigProperty(name = "app.cache.ttl", defaultValue = "3600")
long cacheTtlSeconds;

@ConfigProperty(name = "app.max.connections", defaultValue = "50")
int maxConnections;

@ConfigProperty(name = "app.feature.flag", defaultValue = "false")
boolean featureFlag;
```

## Perfis de Configuração (%dev, %test, %prod)

O Quarkus suporta **perfis** que alteram propriedades baseado no modo de execução.

```properties
# ============================================================
# application.properties - Configuração base
# ============================================================

# --- Configuração padrão (usada quando nenhum perfil está ativo) ---
quarkus.datasource.db-kind=postgresql
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb
quarkus.datasource.username=app_user
quarkus.datasource.password=secret

quarkus.http.port=8080
quarkus.log.level=INFO

# --- Perfil DEV (padrão quando roda com quarkus:dev) ---
%dev.quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb_dev
%dev.quarkus.datasource.username=dev_user
%dev.quarkus.datasource.password=dev_secret
%dev.quarkus.http.port=8080
%dev.quarkus.log.level=DEBUG
%dev.quarkus.log.console.format=%d{HH:mm:ss} %-5p [%c{2.}] (%t) %s%e%n
%dev.quarkus.live-reload.enabled=true
%dev.quarkus.hibernate-orm.log.sql=true

# --- Perfil TEST (usado automaticamente em @QuarkusTest) ---
%test.quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb_test
%test.quarkus.datasource.username=test_user
%test.quarkus.datasource.password=test_secret
%test.quarkus.http.port=8081
%test.quarkus.log.level=WARN
%test.quarkus.hibernate-orm.database.generation=drop-and-create

# --- Perfil PROD (produção) ---
%prod.quarkus.datasource.jdbc.url=${DATABASE_URL:jdbc:postgresql://db:5432/mydb}
%prod.quarkus.datasource.username=${DB_USERNAME}
%prod.quarkus.datasource.password=${DB_PASSWORD}
%prod.quarkus.http.port=8080
%prod.quarkus.log.level=INFO
%prod.quarkus.log.console.json=true

# --- Perfil CUSTOM (staging, por exemplo) ---
%staging.quarkus.datasource.jdbc.url=jdbc:postgresql://staging-db:5432/mydb
%staging.quarkus.log.level=DEBUG
%staging.quarkus.http.port=8080
```

### Ativando Perfis

```bash
# Modo dev (perfil %dev automaticamente)
./mvnw quarkus:dev

# Modo prod (perfil %prod automaticamente)
java -jar target/quarkus-app/quarkus-run.jar

# Perfil customizado
QUARKUS_PROFILE=staging java -jar target/quarkus-app/quarkus-run.jar

# Via system property
java -Dquarkus.profile=staging -jar target/quarkus-app/quarkus-run.jar
```

### Verificando Perfil Ativo

```java
package com.example.info;

import io.quarkus.runtime.configuration.ProfileManager;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path("/profile");

@Path("/profile")
@ApplicationScoped
public class ProfileResource {

    @GET
    public String getProfile() {
        return ProfileManager.getActiveProfile(); // "dev", "test", "prod", "staging"
    }
}
```

## ConfigSource Ordering (Precedência)

O Quarkus busca configuração em múltiplas fontes com **ordem de precedência**. Valores de fontes com maior precedência sobrescrevem os de fontes com menor precedência.

### Ordem de Precedência (maior para menor)

| Prioridade | Fonte | Exemplo |
|-----------|-------|---------|
| 1 | System properties | `-Dapp.valor=123` |
| 2 | Environment variables | `APP_VALOR=123` |
| 3 | Profile-specific env vars | `APP__DEV__VALOR=123` |
| 4 | `application.properties` do profile | `%dev.application.properties` |
| 5 | `application.properties` base | `application.properties` |
| 6 | `application.yaml` do profile | `%dev.application.yaml` |
| 7 | `application.yaml` base | `application.yaml` |
| 8 | ConfigSource customizados | Implementações de `org.eclipse.microprofile.config.spi.ConfigSource` |
| 9 | Valores default do `@ConfigProperty` | `defaultValue = "..."` |

### Exemplo Prático de Precedência

```properties
# application.properties (base)
app.database.url=jdbc:postgresql://localhost:5432/mydb
app.database.pool-size=10
app.log.level=INFO
```

```bash
# Environment variable sobrescreve o properties
export APP_DATABASE_URL=jdbc:postgresql://prod-db:5432/mydb

# System property sobrescreve environment variable
java -Dapp.database.url=jdbc:postgresql://override-db:5432/mydb \
     -jar target/quarkus-app/quarkus-run.jar

# Resultado: app.database.url = jdbc:postgresql://override-db:5432/mydb
```

### Environment Variables - Mapeamento

Environment variables usam **convenção de nomenclatura** diferente de properties:

```properties
# No application.properties:
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb

# No ambiente (Linux/Unix):
# Ponto -> underline, tudo maiúsculo
export QUARKUS_DATASOURCE_JDBC_URL=jdbc:postgresql://prod-db:5432/mydb

# Para properties com hífens:
# quarkus.http.cors -> QUARKUS_HTTP_CORS
export QUARKUS_HTTP_CORS=true
```

**Convenção de conversão:**
1. `.` (ponto) → `_` (underscore)
2. Tudo em maiúsculas
3. Hífens `-` são mantidos como `_`

```java
// Config com hífens
@ConfigProperty(name = "app.api-base-url")
String apiBaseUrl;
```

```bash
# Environment variable equivalente
export APP_API_BASE_URL=https://api.example.com
# OU (MicroProfile Config 1.4+)
export APP__API__BASE__URL=https://api.example.com  # __ como separador de segmentos
```

## @ConfigMapping - Type-Safe Configuration

`@ConfigMapping` é a abordagem **recomendada pelo Quarkus** para configuração complexa. Oferece validação em compile-time e autocomplete no IDE.

### Exemplo Básico

```java
package com.example.config;

import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithName;
import io.smallrye.config.WithDefault;
import java.util.Optional;
import java.util.List;

@ConfigMapping(prefix = "app.database")
public interface DatabaseConfig {

    String url();

    String username();

    String password();

    @WithDefault("10")
    int poolSize();

    @WithDefault("PT30S")
    java.time.Duration timeout();

    Optional<String> schema();

    @WithName("max-connections")
    int maxConnections();

    @WithDefault("true")
    boolean healthCheckEnabled();
}
```

```properties
# application.properties
app.database.url=jdbc:postgresql://localhost:5432/mydb
app.database.username=app_user
app.database.password=secret123
app.database.pool-size=20
app.database.timeout=PT60S
app.database.schema=public
app.database.max-connections=100
app.database.health-check-enabled=true
```

```java
// Usando o ConfigMapping
package com.example.service;

import com.example.config.DatabaseConfig;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class DatabaseService {

    private final DatabaseConfig dbConfig;

    @Inject
    public DatabaseService(DatabaseConfig dbConfig) {
        this.dbConfig = dbConfig;
    }

    public void conectar() {
        System.out.println("Conectando a: " + dbConfig.url());
        System.out.println("Pool size: " + dbConfig.poolSize());
        System.out.println("Timeout: " + dbConfig.timeout());

        dbConfig.schema().ifPresent(schema ->
            System.out.println("Usando schema: " + schema)
        );
    }
}
```

### ConfigMapping com Grupos Aninhados

```java
@ConfigMapping(prefix = "app")
public interface AppConfig {

    DatabaseConfig database();

    CacheConfig cache();

    SecurityConfig security();

    interface DatabaseConfig {
        String url();
        String username();
        String password();

        PoolConfig pool();

        interface PoolConfig {
            @WithDefault("10")
            int minSize();

            @WithDefault("50")
            int maxSize();

            @WithDefault("PT5M")
            java.time.Duration idleTimeout();
        }
    }

    interface CacheConfig {
        @WithDefault("true")
        boolean enabled();

        @WithDefault("3600")
        long ttlSeconds();

        RedisConfig redis();

        interface RedisConfig {
            String host();

            @WithDefault("6379")
            int port();

            Optional<String> password();
        }
    }

    interface SecurityConfig {
        @WithDefault("true")
        boolean corsEnabled();

        List<String> allowedOrigins();

        @WithDefault("3600")
        long jwtExpirationSeconds();
    }
}
```

```properties
# application.properties correspondente
app.database.url=jdbc:postgresql://localhost:5432/mydb
app.database.username=user
app.database.password=secret
app.database.pool.min-size=5
app.database.pool.max-size=30
app.database.pool.idle-timeout=PT10M

app.cache.enabled=true
app.cache.ttl-seconds=7200
app.cache.redis.host=localhost
app.cache.redis.port=6379

app.security.cors-enabled=true
app.security.allowed-origins=https://app.com,https://admin.app.com
app.security.jwt-expiration-seconds=7200
```

```java
// Uso
@ApplicationScoped
public class AppService {

    private final AppConfig config;

    @Inject
    public AppService(AppConfig config) {
        this.config = config;
    }

    public void info() {
        System.out.println("DB URL: " + config.database().url());
        System.out.println("DB Pool Max: " + config.database().pool().maxSize());
        System.out.println("Cache TTL: " + config.cache().ttlSeconds());
        System.out.println("Redis Host: " + config.cache().redis().host());
        System.out.println("JWT Expiration: " + config.security().jwtExpirationSeconds());
    }
}
```

### ConfigMapping com Map (Propriedades Dinâmicas)

```java
@ConfigMapping(prefix = "app.datasources")
public interface DataSourceConfig {

    // Map para datasources dinâmicos
    // app.datasources.sources.primary.url
    // app.datasources.sources.replica.url
    @WithName("sources")
    Map<String, SourceConfig> sources();

    interface SourceConfig {
        String url();
        String username();
        String password();

        @WithDefault("5")
        int poolSize();
    }
}
```

```properties
app.datasources.sources.primary.url=jdbc:postgresql://primary:5432/db
app.datasources.sources.primary.username=writer
app.datasources.sources.primary.password=secret
app.datasources.sources.primary.pool-size=10

app.datasources.sources.replica.url=jdbc:postgresql://replica:5432/db
app.datasources.sources.replica.username=reader
app.datasources.sources.replica.password=secret
app.datasources.sources.replica.pool-size=5
```

```java
@ApplicationScoped
public class DataSourceManager {

    private final DataSourceConfig config;

    @Inject
    public DataSourceManager(DataSourceConfig config) {
        this.config = config;
    }

    public void printDataSources() {
        config.sources().forEach((name, source) ->
            System.out.println(name + " -> " + source.url() + " (pool: " + source.poolSize() + ")")
        );
    }
}
```

### @ConfigProperties (estilo classe)

Alternativa ao `@ConfigMapping` usando classes concretas (não interfaces).

```java
package com.example.config;

import io.smallrye.config.ConfigProperties;
import io.smallrye.config.WithDefault;
import jakarta.enterprise.context.ApplicationScoped;

@ConfigProperties(prefix = "app.email")
@ApplicationScoped
public class EmailConfig {

    private String host;
    private int port;
    private String username;
    private String password;

    @WithDefault("false")
    private boolean tlsEnabled;

    @WithDefault("PT30S")
    private java.time.Duration timeout;

    // Getters e setters são necessários
    public String getHost() { return host; }
    public void setHost(String host) { this.host = host; }

    public int getPort() { return port; }
    public void setPort(int port) { this.port = port; }

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }

    public boolean isTlsEnabled() { return tlsEnabled; }
    public void setTlsEnabled(boolean tlsEnabled) { this.tlsEnabled = tlsEnabled; }

    public java.time.Duration getTimeout() { return timeout; }
    public void setTimeout(java.time.Duration timeout) { this.timeout = timeout; }
}
```

## Validação de Configuração

### Validação com Bean Validation

O Quarkus suporta validação de configuração usando Hibernate Validator.

```java
package com.example.config;

import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithDefault;
import jakarta.validation.constraints.*;

@ConfigMapping(prefix = "app.server")
public interface ServerConfig {

    @NotBlank(message = "O host do servidor é obrigatório")
    String host();

    @Port(message = "A porta deve estar entre 1 e 65535")
    int port();

    @Min(value = 1, message = "Threads mínimas deve ser >= 1")
    @Max(value = 1000, message = "Threads máximas deve ser <= 1000")
    @WithDefault("10")
    int minThreads();

    @Min(value = 1, message = "Threads máximas deve ser >= 1")
    @WithDefault("50")
    int maxThreads();

    @NotNull(message = "O ambiente é obrigatório")
    String environment();

    @Pattern(regexp = "^(dev|staging|prod)$", message = "Ambiente inválido")
    String environmentAlias();
}
```

### Validação Customizada com Validator

```java
package com.example.config;

import io.smallrye.config.ConfigMapping;
import jakarta.annotation.PostConstruct;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ConfigMapping(prefix = "app")
@ApplicationScoped
public interface ValidatedConfig {

    String minConnections();
    String maxConnections();
    String timeoutSeconds();

    // Método de validação customizada (PostConstruct)
    default void validate() {
        int min = Integer.parseInt(minConnections());
        int max = Integer.parseInt(maxConnections());
        int timeout = Integer.parseInt(timeoutSeconds());

        if (min >= max) {
            throw new IllegalStateException(
                "minConnections (" + min + ") deve ser menor que maxConnections (" + max + ")"
            );
        }

        if (timeout <= 0 || timeout > 300) {
            throw new IllegalStateException(
                "timeoutSeconds deve estar entre 1 e 300, mas foi: " + timeout
            );
        }
    }
}
```

### Falha Rápida em Startup

```java
package com.example.config;

import io.quarkus.runtime.Startup;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@Startup // Garante que seja instanciado no startup
@ApplicationScoped
public class ConfigValidator {

    @Inject
    ValidatedConfig config;

    void onStart(@jakarta.enterprise.event.Observes io.quarkus.runtime.StartupEvent event) {
        config.validate(); // Valida e falha rápido se houver erro
    }
}
```

## Dynamic Config com ConfigProvider

Acesse configuração programaticamente, sem injeção. Útil para valores dinâmicos ou acesso fora do contexto CDI.

```java
package com.example.util;

import org.eclipse.microprofile.config.Config;
import org.eclipse.microprofile.config.ConfigProvider;
import org.eclipse.microprofile.config.spi.ConfigSource;

import java.util.Optional;

public class ConfigUtils {

    // Acesso básico via ConfigProvider
    public static String getProperty(String name) {
        return ConfigProvider.getConfig()
            .getValue(name, String.class);
    }

    // Acesso com Optional
    public static Optional<String> getOptionalProperty(String name) {
        return ConfigProvider.getConfig()
            .getOptionalValue(name, String.class);
    }

    // Acesso com tipo
    public static int getIntProperty(String name, int defaultValue) {
        Config config = ConfigProvider.getConfig();
        return config.getOptionalValue(name, Integer.class)
            .orElse(defaultValue);
    }

    // Listar todas as sources de configuração
    public static void printConfigSources() {
        Config config = ConfigProvider.getConfig();
        Iterable<ConfigSource> sources = config.getConfigSources();
        sources.forEach(source ->
            System.out.println(source.getName() + " (ordinal: " + source.getOrdinal() + ")")
        );
    }

    // Listar todas as propriedades
    public static void printAllProperties() {
        Config config = ConfigProvider.getConfig();
        config.getPropertyNames().forEach(name -> {
            config.getOptionalValue(name, String.class)
                .ifPresent(value -> System.out.println(name + "=" + value));
        });
    }
}
```

### Config Dinâmico (Runtime)

Para cenários onde a configuração pode mudar em runtime (ex: ConfigMaps do Kubernetes):

```java
package com.example.config;

import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.config.ConfigProvider;
import java.util.Optional;

@ApplicationScoped
public class DynamicConfigService {

    // Lê configuração a cada chamada (não cached)
    public boolean isFeatureEnabled(String featureName) {
        String propName = "app.features." + featureName + ".enabled";
        return ConfigProvider.getConfig()
            .getOptionalValue(propName, Boolean.class)
            .orElse(false);
    }

    public String getConfigValue(String key, String defaultValue) {
        return ConfigProvider.getConfig()
            .getOptionalValue(key, String.class)
            .orElse(defaultValue);
    }

    public int getConfigValueAsInt(String key, int defaultValue) {
        return ConfigProvider.getConfig()
            .getOptionalValue(key, Integer.class)
            .orElse(defaultValue);
    }
}
```

**Atenção:** O Quarkus resolve a maioria das configurações em **build-time**. Propriedades marcadas como `build time only` não podem ser alteradas em runtime.

```properties
# Propriedade build-time (não pode ser alterada em runtime)
quarkus.http.port=8080

# Propriedade runtime (pode ser alterada)
quarkus.log.level=DEBUG

# Para ver quais propriedades são build-time vs runtime:
# Consulte a documentação de cada extensão
```

### ConfigSource Customizado

```java
package com.example.config;

import org.eclipse.microprofile.config.spi.ConfigSource;
import java.util.HashMap;
import java.util.Map;
import java.util.Set;

public class DatabaseConfigSource implements ConfigSource {

    private final Map<String, String> properties = new HashMap<>();

    public DatabaseConfigSource() {
        // Carrega configuração de um banco de dados
        loadFromDatabase();
    }

    private void loadFromDatabase() {
        // Simulação - em produção, buscaria do banco
        properties.put("app.feature.darkMode", "true");
        properties.put("app.feature.betaApi", "false");
    }

    @Override
    public Map<String, String> getProperties() {
        return properties;
    }

    @Override
    public Set<String> getPropertyNames() {
        return properties.keySet();
    }

    @Override
    public String getValue(String propertyName) {
        return properties.get(propertyName);
    }

    @Override
    public String getName() {
        return "DatabaseConfigSource";
    }

    @Override
    public int getOrdinal() {
        return 150; // Entre env vars (300) e application.properties (100)
    }
}
```

```
# Registrar via ServiceLoader
# META-INF/services/org.eclipse.microprofile.config.spi.ConfigSource
com.example.config.DatabaseConfigSource
```

## application.yaml (Alternativa ao .properties)

O Quarkus também suporta YAML como formato de configuração.

```xml
<!-- Dependência necessária -->
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-config-yaml</artifactId>
</dependency>
```

```yaml
# application.yaml
quarkus:
  datasource:
    db-kind: postgresql
    jdbc:
      url: jdbc:postgresql://localhost:5432/mydb
    username: app_user
    password: secret

  http:
    port: 8080

app:
  database:
    url: jdbc:postgresql://localhost:5432/mydb
    pool-size: 20
    timeout: PT30S
  cache:
    enabled: true
    ttl-seconds: 3600
    redis:
      host: localhost
      port: 6379

---
# Perfil dev (separado por ---)
quarkus:
  profile: dev
  datasource:
    jdbc:
      url: jdbc:postgresql://localhost:5432/mydb_dev
  log:
    level: DEBUG

app:
  database:
    url: jdbc:postgresql://localhost:5432/mydb_dev
```

## Boas Práticas

### 1. Prefira @ConfigMapping sobre @ConfigProperty

```java
// ✅ MELHOR - ConfigMapping agrupado
@ConfigMapping(prefix = "app.database")
public interface DatabaseConfig {
    String url();
    int poolSize();
    java.time.Duration timeout();
}

// ❌ EVITAR - @ConfigProperty disperso
@ApplicationScoped
public class Service {
    @ConfigProperty(name = "app.database.url") String url;
    @ConfigProperty(name = "app.database.pool-size") int poolSize;
    @ConfigProperty(name = "app.database.timeout") Duration timeout;
    // Duplicado em cada service que precisa...
}
```

### 2. Use Valores Default Explicitamente

```java
// ✅ MELHOR - Default explícito e documentado
@ConfigProperty(name = "app.retry.max", defaultValue = "3")
int maxRetries;

// ❌ EVITAR - Sem default, pode falhar em startup
@ConfigProperty(name = "app.retry.max")
int maxRetries; // Falha se a propriedade não existir
```

### 3. Valide Configuração no Startup

```java
// ✅ Validação no startup - falha rápido
@Startup
@ApplicationScoped
public class StartupConfigValidator {

    @Inject AppConfig config;

    void validate(@Observes StartupEvent event) {
        // Valida e falha rápido
    }
}
```

### 4. Use Perfis para Ambientes

```properties
# ✅ Separado por perfis
%dev.quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/dev
%test.quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/test
%prod.quarkus.datasource.jdbc.url=${DATABASE_URL}

# ❌ EVITAR - Um único valor para todos os ambientes
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb
```

### 5. Secrets via Environment Variables

```properties
# ✅ Referência a variáveis de ambiente (secrets)
%prod.quarkus.datasource.password=${DB_PASSWORD}
%prod.quarkus.datasource.username=${DB_USERNAME}

# ❌ EVITAR - Senhas hardcoded
quarkus.datasource.password=senha123
```

## Troubleshooting

### Propriedade Não Encontrada

```
io.smallrye.config.ConfigMappingInterface$MissingConfigException:
  SRCFG00014: The config property app.database.url is required but it could not be found
```

**Solução:** Adicione a propriedade ao `application.properties` ou use `@WithDefault` / `Optional`.

### Build-time Property Cannot Be Changed

```
WARNING: quarkus.http.port cannot be changed at runtime
```

**Solução:** Propriedades build-time só podem ser alteradas antes do build. Use environment variables ou recompile com o valor correto.

### Config Profile Não Ativado

**Solução:** Verifique o profile ativo:
```bash
# Verificar profile
java -Dquarkus.profile=dev -jar app.jar

# Via environment
export QUARKUS_PROFILE=dev
```

## 🔗 Relacionado

- [[00 - Quarkus Core MOC]] - Índice do Core
- [[01 - CDI e Injeção de Dependência]] - Injeção de configuração em beans
- [[03 - ConfigMaps e Secrets]] - Configuração no Kubernetes
- [[03 - Events e Observers]] - Eventos de configuração
- [[04 - Lifecycle e Startup]] - Validação no startup
