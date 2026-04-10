# CDI e Injeção de Dependência no Quarkus

> 💻 [[00 - Quarkus Core MOC]] | [[00 - Quarkus MOC]]

O Quarkus utiliza o **ArC** (Arc CDI Container), uma implementação de CDI (Contexts and Dependency Injection) otimizada para build-time. Diferente de containers CDI tradicionais como Weld, o ArC resolve a maioria dos beans durante a compilação, resultando em menor overhead em runtime e melhor compatibilidade com native images (GraalVM).

## Container ArC

O ArC é uma implementação CDI 4.0 (Jakarta EE 10) projetada especificamente para o Quarkus. Suas principais características:

- **Build-time resolution**: A maioria dos beans é resolvida durante o build, não em runtime
- **Bean archive index**: O ArC indexa todas as classes anotadas durante o build
- **Unused bean removal**: Beans não utilizados são removidos automaticamente do artifact final
- **Native-image friendly**: Compatível com GraalVM native compilation
- **Menor footprint**: Muito mais leve que Weld ou OpenWebBeans

```xml
<!-- ArC vem incluído automaticamente com o Quarkus -->
<!-- Não é necessário adicionar dependência separada -->
<!-- Extensions como quarkus-rest, quarkus-hibernate já trazem ArC -->
```

### Verificando beans no ArC

```bash
# Lista todos os beans detectados pelo ArC durante o build
./mvnw compile -Dquarkus.log.category."io.quarkus.arc".level=DEBUG

# Verifica beans removidos (unused)
./mvnw compile -Dquarkus.arc.remove-unused-beans=all
```

## Scopes (Escopos)

### @ApplicationScoped

Bean com escopo de aplicação. **Uma única instância** compartilhada por toda a aplicação. É o escopo mais comum para serviços.

```java
package com.example.service;

import jakarta.enterprise.context.ApplicationScoped;
import java.util.List;
import java.util.ArrayList;

@ApplicationScoped
public class UsuarioService {

    private final List<String> cache = new ArrayList<>();

    public void adicionarUsuario(String nome) {
        cache.add(nome);
    }

    public List<String> listarUsuarios() {
        return List.copyOf(cache);
    }

    public int totalUsuarios() {
        return cache.size();
    }
}
```

**Características:**
- Instância única (singleton-like, mas com proxy)
- Thread-safe: acesso concorrente requer atenção
- Ideal para: services, repositories, utilitários stateless
- Lifecycle: criado na primeira injeção, destruído no shutdown

### @RequestScoped

Bean com escopo de requisição. **Nova instância** para cada requisição HTTP (ou mensagem, no caso de messaging).

```java
package com.example.resource;

import jakarta.enterprise.context.RequestScoped;
import java.time.Instant;
import java.util.UUID;

@RequestScoped
public class RequestInfo {

    private final String requestId = UUID.randomUUID().toString();
    private final Instant startedAt = Instant.now();

    public String getRequestId() {
        return requestId;
    }

    public Instant getStartedAt() {
        return startedAt;
    }

    public long getDurationMillis() {
        return Instant.now().toEpochMilli() - startedAt.toEpochMilli();
    }
}
```

```java
// Injeção em um JAX-RS Resource
package com.example.resource;

import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path("/request-info");

@Path("/request-info")
public class RequestInfoResource {

    @Inject
    RequestInfo requestInfo; // Nova instância por requisição

    @GET
    public InfoResponse getInfo() {
        return new InfoResponse(
            requestInfo.getRequestId(),
            requestInfo.getStartedAt()
        );
    }
}
```

**Características:**
- Instância nova por requisição HTTP
- Ideal para: dados contextuais da requisição, traces IDs
- Destruído ao final da requisição
- **Atenção**: não use para guardar estado entre requisições

### @Singleton

Bean com escopo singleton puro. **Sem proxy**, instância direta. Diferente de `@ApplicationScoped`, não há proxy envolvido.

```java
package com.example.config;

import io.quarkus.runtime.Startup;
import jakarta.inject.Singleton;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Singleton
public class CacheConfig {

    private final Map<String, Object> cache = new ConcurrentHashMap<>();

    public void put(String key, Object value) {
        cache.put(key, value);
    }

    public Object get(String key) {
        return cache.get(key);
    }

    public boolean containsKey(String key) {
        return cache.containsKey(key);
    }
}
```

**Diferenças entre @Singleton e @ApplicationScoped:**

| Aspecto | @Singleton | @ApplicationScoped |
|---------|-----------|-------------------|
| Proxy | Não (instância direta) | Sim (proxy CDI) |
| Métodos @PostConstruct | Executados no bean real | Executados no bean real (proxy delega) |
| Performance | Ligeiramente melhor | Pequeno overhead do proxy |
| Native image | Totalmente compatível | Compatível (com limitações em certos cenários) |
| Recomendação | Beans simples, stateless | Beans que precisam de proxy ou interceptors |

**Quando usar @Singleton:**
- Beans simples que não precisam de proxy
- Configurações imutáveis
- Quando performance é crítica e não há necessidade de interceptors

**Quando usar @ApplicationScoped:**
- Beans que usam interceptors (@Transactional, @CacheResult)
- Beans que podem ser mockados em testes
- Quando precisa de lazy initialization

## Injeção de Dependência

### @Inject - Injeção por Construtor (Boa Prática)

A **injeção por construtor** é a abordagem recomendada. Facilita testes, deixa dependências explícitas e evita campos `null` durante a construção.

```java
package com.example.resource;

import com.example.service.UsuarioService;
import com.example.service.EmailService;
import com.example.repository.UsuarioRepository;

import jakarta.inject.Inject;
import jakarta.ws.rs.Path("/usuarios");

@Path("/usuarios")
public class UsuarioResource {

    private final UsuarioService usuarioService;
    private final EmailService emailService;
    private final UsuarioRepository usuarioRepository;

    // Construtor com @Inject (obrigatório para beans com múltiplos campos)
    @Inject
    public UsuarioResource(
            UsuarioService usuarioService,
            EmailService emailService,
            UsuarioRepository usuarioRepository) {
        this.usuarioService = usuarioService;
        this.emailService = emailService;
        this.usuarioRepository = usuarioRepository;
    }

    // Métodos do resource...
}
```

**Regra importante:** Se o bean tem **apenas um construtor**, o `@Inject` é opcional (CDI 2.0+).

```java
// @Inject opcional com construtor único
@Path("/usuarios")
public class UsuarioResource {

    private final UsuarioService usuarioService;

    // @Inject é opcional aqui (único construtor)
    public UsuarioResource(UsuarioService usuarioService) {
        this.usuarioService = usuarioService;
    }
}
```

**Injeção por campo (não recomendada, mas comum):**

```java
// Funciona, mas dificulta testes unitários
@Path("/usuarios")
public class UsuarioResource {

    @Inject
    UsuarioService usuarioService; // Campo package-private, difícil de mockar

    // Tests precisam de CDI ou reflection para injetar mock
}
```

**Por que construtor é melhor:**

```java
// TESTE UNITÁRIO SEM CDI - fácil com construtor
@Test
void testCriarUsuario() {
    // Mock as dependências
    UsuarioService mockService = mock(UsuarioService.class);
    EmailService mockEmail = mock(EmailService.class);
    UsuarioRepository mockRepo = mock(UsuarioRepository.class);

    // Injeta manualmente via construtor
    UsuarioResource resource = new UsuarioResource(mockService, mockEmail, mockRepo);

    // Testa sem precisar do container CDI
    // ...
}
```

### @Inject - Injeção por Setter

Útil quando precisa de lógica adicional durante a injeção.

```java
package com.example.service;

import com.example.config.AppConfig;

import jakarta.inject.Inject;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class ConfiguracaoService {

    private AppConfig config;

    @Inject
    public void setConfig(AppConfig config) {
        // Lógica adicional durante injeção
        this.config = config;
        this.validarConfig(config);
    }

    private void validarConfig(AppConfig config) {
        if (config.getTimeout() <= 0) {
            throw new IllegalArgumentException("Timeout deve ser positivo");
        }
    }
}
```

## @Produces - Producer Methods e Fields

Producer methods permitem criar beans que não são instanciados diretamente pelo container, mas sim por lógica customizada.

### Producer Method Básico

```java
package com.example.producer;

import io.vertx.mutiny.pgclient.PgPool;
import io.smallrye.mutiny.Uni;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.enterprise.inject.Disposes;
import org.eclipse.microprofile.config.inject.ConfigProperty;

@ApplicationScoped
public class DatabaseProducer {

    @ConfigProperty(name = "quarkus.datasource.jdbc.url")
    String jdbcUrl;

    @ConfigProperty(name = "quarkus.datasource.username")
    String username;

    @ConfigProperty(name = "quarkus.datasource.password")
    String password;

    @Produces
    @ApplicationScoped
    public PgPool producePgPool() {
        // Criação customizada do PgPool
        return PgPool.pool(
            jdbcUrl,
            new io.vertx.pgclient.PgConnectOptions()
                .setUser(username)
                .setPassword(password)
        );
    }

    public void disposePgPool(@Disposes PgPool pool) {
        // Cleanup customizado
        pool.close().await().indefinitely();
    }
}
```

### Producer com Qualificadores

```java
// Qualificador customizado
package com.example.qualifier;

import jakarta.inject.Qualifier;
import java.lang.annotation.Retention;
import java.lang.annotation.Target;
import static java.lang.annotation.ElementType.*;
import static java.lang.annotation.RetentionPolicy.RUNTIME;

@Qualifier
@Retention(RUNTIME)
@Target({FIELD, TYPE, METHOD, PARAMETER})
public @interface PrimaryDataSource {
}
```

```java
// Usando o qualificador no producer
package com.example.producer;

import com.example.qualifier.PrimaryDataSource;
import javax.sql.DataSource;

import jakarta.enterprise.inject.Produces;
import jakarta.enterprise.inject.Default;

public class DataSourceProducer {

    @Produces
    @PrimaryDataSource
    @ApplicationScoped
    public DataSource createPrimaryDataSource() {
        // Cria o datasource primário
        return criarDataSource("jdbc:postgresql://primary-db:5432/mydb");
    }

    @Produces
    @ApplicationScoped
    public DataSource createDefaultDataSource() {
        // DataSource default (sem qualificador especial)
        return criarDataSource("jdbc:postgresql://default-db:5432/mydb");
    }
}
```

```java
// Injetando com qualificador
package com.example.service;

import com.example.qualifier.PrimaryDataSource;

import jakarta.inject.Inject;
import jakarta.enterprise.context.ApplicationScoped;
import javax.sql.DataSource;

@ApplicationScoped
public class RelatorioService {

    private final DataSource primaryDs;
    private final DataSource defaultDs;

    @Inject
    public RelatorioService(
            @PrimaryDataSource DataSource primaryDs,
            @jakarta.enterprise.inject.Default DataSource defaultDs) {
        this.primaryDs = primaryDs;
        this.defaultDs = defaultDs;
    }
}
```

### Producer Field

```java
package com.example.producer;

import java.time.Clock;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;

@ApplicationScoped
public class ClockProducer {

    @Produces
    @ApplicationScoped
    Clock clock = Clock.systemUTC(); // Field producer
}
```

## @Named - Beans Nomeados

`@Named` atribui um nome EL (Expression Language) ao bean, útil para templates (Qute) e integração com frameworks.

```java
package com.example.bean;

import jakarta.inject.Named;
import jakarta.enterprise.context.RequestScoped;

@Named("usuarioBean") // Nome EL: #{usuarioBean}
@RequestScoped
public class UsuarioBean {

    private String nome;
    private String email;

    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

```html
<!-- Template Qute usando bean nomeado -->
<!-- resources/templates/usuario.html -->
<!DOCTYPE html>
<html>
<body>
    <h1>Olá, {usuarioBean.nome}</h1>
    <p>Email: {usuarioBean.email}</p>
</body>
</html>
```

**Sem @Named, o bean ainda existe no CDI, mas não é acessível via EL.**

```java
// Sem @Named - acessível apenas via @Inject
@ApplicationScoped
public class InternalService {
    // Funciona normalmente com @Inject
    // Não acessível via EL expressions
}
```

## @Alternative e @Default

### @Default (implícito)

Por padrão, **todo bean CDI é @Default**. Não é necessário declarar explicitamente.

```java
// Estes dois beans são equivalentes:

@ApplicationScoped
public class EmailServiceDefault {
    // @Default implícito
}

@ApplicationScoped
@jakarta.enterprise.inject.Default
public class EmailServiceExplicit {
    // @Default explícito (redundante)
}
```

### @Alternative - Implementações Alternativas

`@Alternative` marca um bean como alternativa ao bean default. Útil para testes, mocks e implementações específicas de ambiente.

```java
// Bean default - produção
package com.example.service;

import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class SmtpEmailService implements EmailService {
    // @Default implícito - usado em produção

    @Override
    public void enviar(String destino, String assunto, String corpo) {
        // Envia email via SMTP real
        System.out.println("Enviando email real para " + destino);
    }
}
```

```java
// Bean alternativo - testes
package com.example.service;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Alternative;
import java.util.ArrayList;
import java.util.List;

@Alternative
@ApplicationScoped
public class MockEmailService implements EmailService {

    private final List<Email> emailsEnviados = new ArrayList<>();

    @Override
    public void enviar(String destino, String assunto, String corpo) {
        // Simula envio - apenas registra
        emailsEnviados.add(new Email(destino, assunto, corpo));
    }

    public List<Email> getEmailsEnviados() {
        return List.copyOf(emailsEnviados);
    }

    public void limpar() {
        emailsEnviados.clear();
    }

    public record Email(String destino, String assunto, String corpo) {}
}
```

**Ativando @Alternative via configuração:**

```properties
# application.properties - ativa o bean alternativo
quarkus.arc.selected-alternatives=com.example.service.MockEmailService

# Ou por package
quarkus.arc.selected-alternatives=com.example.service.*
```

**Ativando @Alternative via @Priority:**

```java
import jakarta.annotation.Priority;
import jakarta.enterprise.inject.Alternative;

@Alternative
@Priority(1) // Maior prioridade = preferido
@ApplicationScoped
public class MockEmailService implements EmailService {
    // Este será escolhido sobre o default se @Priority for maior
}
```

### Múltiplas Alternativas

```java
// Alternativa para ambiente de staging
@Alternative
@Staging // Qualificador customizado
@ApplicationScoped
public class StagingEmailService implements EmailService {
    @Override
    public void enviar(String destino, String assunto, String corpo) {
        // Envia para um ambiente de staging (não envia real)
    }
}
```

## Quarkus CDI vs Spring

### Diferenças Fundamentais

| Aspecto | Quarkus (ArC/CDI) | Spring (@Component/@Service) |
|---------|------------------|---------------------------|
| Resolução | **Build-time** (ArC indexa beans durante compile) | **Runtime** (component scanning em runtime) |
| Performance | Startup mais rápido (beans já resolvidos) | Startup mais lento (scanning em runtime) |
| Native Image | Totalmente compatível (ArC é native-friendly) | Spring Native requer AOT processing adicional |
| Proxy | Proxy gerado em build-time | Proxy gerado em runtime (CGLIB/JDK) |
| Unused beans | Removidos automaticamente | Todos os beans detectados são carregados |
| Configurabilidade | Menos flexível em runtime, mais em build-time | Mais flexível em runtime |

### Equivalência de Anotações

```java
// === SPRING ===
@Service
public class SpringUsuarioService {
    // Bean singleton com escopo de aplicação
}

@Repository
public class SpringUsuarioRepository {
    // Bean de repositório (com tradução de exceptions)
}

@Component
public class SpringEmailComponent {
    // Bean genérico
}

@RestController
public class SpringUsuarioController {
    // Controller REST
}

// === QUARKUS (CDI) ===
@ApplicationScoped  // Equivalente a @Service
public class QuarkusUsuarioService {
    // Bean com escopo de aplicação
}

@ApplicationScoped  // Não há @Repository nativo no Quarkus
public class QuarkusUsuarioRepository {
    // Use @ApplicationScoped para repositórios
}

@ApplicationScoped  // Equivalente a @Component
public class QuarkusEmailComponent {
    // Bean genérico com escopo de aplicação
}

@Path("/usuarios")  // Equivalente a @RestController
public class QuarkusUsuarioResource {
    // Resource REST (usando JAX-RS)
}
```

### Diferenças na Injeção

```java
// === SPRING ===
@Service
public class SpringUsuarioService {
    @Autowired  // Opcional desde Spring 4.3 (construtor único)
    private final UsuarioRepository repository;

    public SpringUsuarioService(UsuarioRepository repository) {
        this.repository = repository;
    }
}

// === QUARKUS (CDI) ===
@ApplicationScoped
public class QuarkusUsuarioService {
    // @Inject opcional com construtor único (CDI 2.0+)
    private final UsuarioRepository repository;

    public QuarkusUsuarioService(UsuarioRepository repository) {
        this.repository = repository;
    }

    // Com múltiplos construtores, @Inject é obrigatório:
    // @Inject
    // public QuarkusUsuarioService(UsuarioRepository repo, EmailService email) { ... }
}
```

### Conditional Beans

```java
// === SPRING ===
@Service
@ConditionalOnProperty(name = "feature.enabled", havingValue = "true")
public class FeatureService { }

// === QUARKUS (CDI) ===
@ApplicationScoped
@io.quarkus.arc.IfBuildProperty(name = "feature.enabled", stringValue = "true")
public class FeatureService { }

// Ou com perfil:
@ApplicationScoped
@io.quarkus.arc.profile.IfBuildProfile("dev")
public class DevOnlyService { }
```

## Boas Práticas

### 1. Prefira Injeção por Construtor

```java
// ✅ BOA PRÁTICA
@ApplicationScoped
public class PedidoService {

    private final PedidoRepository repository;
    private final EmailService emailService;

    @Inject
    public PedidoService(PedidoRepository repository, EmailService emailService) {
        this.repository = repository;
        this.emailService = emailService;
    }
}

// ❌ EVITAR - injeção por campo
@ApplicationScoped
public class PedidoService {

    @Inject
    PedidoRepository repository; // Dificulta testes unitários

    @Inject
    EmailService emailService;
}
```

### 2. Use o Scope Mais Restrito Possível

```java
// ✅ Stateless service - ApplicationScoped
@ApplicationScoped
public class CalculadoraImpostoService {
    public BigDecimal calcular(BigDecimal valor) {
        return valor.multiply(new BigDecimal("0.15"));
    }
}

// ✅ Dados de requisição - RequestScoped
@RequestScoped
public class RequestContext {
    private String traceId;
    private Instant startedAt;
}

// ❌ EVITAR - ApplicationScoped com estado mutável compartilhado
@ApplicationScoped
public class CarrinhoService {
    private Map<String, List<Item>> carrinhos = new ConcurrentHashMap<>();
    // CUIDADO: estado compartilhado entre todas as threads!
}
```

### 3. Evite Field Injection em Tests

```java
// ✅ TESTE UNITÁRIO LIMPO (sem CDI)
@Test
void testCalcularTotal() {
    PedidoRepository mockRepo = mock(PedidoRepository.class);
    when(mockRepo.findById(1L)).thenReturn(new Pedido(1L, 100.0));

    PedidoService service = new PedidoService(mockRepo); // Construtor limpo

    BigDecimal total = service.calcularTotal(1L);

    assertEquals(new BigDecimal("115.0"), total);
}

// ❌ TESTE COM CDI - mais lento e complexo
@QuarkusTest
class PedidoServiceComCdiTest {

    @Inject
    PedidoService service; // Precisa subir o container

    @Test
    void testCalcularTotal() {
        // Mais lento, depende do Quarkus
    }
}
```

### 4. Use Producer Methods para Recursos Externos

```java
// ✅ Producer para recursos que precisam de cleanup
@ApplicationScoped
public class HttpClientProducer {

    @ConfigProperty(name = "api.base.url")
    String baseUrl;

    @Produces
    @ApplicationScoped
    public CloseableHttpClient produceHttpClient() {
        return HttpClients.custom()
            .setConnectionManager(new PoolingHttpClientConnectionManager())
            .setDefaultRequestConfig(RequestConfig.custom()
                .setConnectTimeout(Timeout.ofSeconds(5))
                .build())
            .build();
    }

    public void disposeHttpClient(@Disposes CloseableHttpClient client) {
        try {
            client.close();
        } catch (IOException e) {
            // log
        }
    }
}
```

### 5. Declare Dependências Explicitamente

```java
// ✅ Dependências claras e explícitas
@ApplicationScoped
public class NotificacaoService {

    private final EmailService emailService;
    private final SmsService smsService;
    private final PushService pushService;

    @Inject
    public NotificacaoService(
            EmailService emailService,
            SmsService smsService,
            PushService pushService) {
        this.emailService = emailService;
        this.smsService = smsService;
        this.pushService = pushService;
    }
}
```

## Troubleshooting

### Ambiguous Resolution

```
ERROR: Ambiguous dependencies for type [EmailService]
  - available beans: [SmtpEmailService, MockEmailService]
```

**Solução:** Use `@Alternative` + `@Priority` ou qualificadores customizados.

```java
@Alternative
@Priority(1)
@ApplicationScoped
public class SmtpEmailService implements EmailService { }
```

### Unsatisfied Resolution

```
ERROR: Unsatisfied dependency for type [RelatorioRepository]
```

**Solução:** Verifique se a classe tem uma anotação de scope CDI (`@ApplicationScoped`, etc.) e está em um bean archive indexado.

```java
// Adicionar scope
@ApplicationScoped
public class RelatorioRepository { }
```

### Bean Não Detectado

Beans em dependências JAR externas podem não ser detectados. Use `beans.xml` ou `@RegisterForReflection`:

```xml
<!-- META-INF/beans.xml na dependência -->
<beans xmlns="https://jakarta.ee/xml/ns/jakartaee"
       bean-discovery-mode="annotated">
</beans>
```

## 🔗 Relacionado

- [[00 - Quarkus Core MOC]] - Índice do Core
- [[02 - Configuration]] - Configuração no Quarkus
- [[03 - Events e Observers]] - Sistema de eventos
- [[04 - Lifecycle e Startup]] - Lifecycle de beans
- [[01 - Hibernate ORM com Panache]] - Panache usa CDI internamente
- [[01 - RESTEasy Reactive]] - Resources são beans CDI
