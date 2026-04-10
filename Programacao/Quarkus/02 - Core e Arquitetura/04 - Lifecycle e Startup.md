# Lifecycle e Startup no Quarkus

> 💻 [[00 - Quarkus Core MOC]] | [[00 - Quarkus MOC]]

O Quarkus oferece múltiplos mecanismos para gerenciar o **ciclo de vida** de beans e da aplicação: callbacks CDI (`@PostConstruct`, `@PreDestroy`), eventos de lifecycle (`StartupEvent`, `ShutdownEvent`), service bindings e inicialização em build-time (`@Recorder`).

## @PostConstruct e @PreDestroy

Callbacks do ciclo de vida do bean CDI. Executados pelo container quando o bean é criado e destruído.

### @PostConstruct

Executado **imediatamente após** a injeção de dependências, antes do bean ser disponibilizado para uso.

```java
package com.example.lifecycle;

import com.example.config.DatabaseConfig;
import com.example.config.CacheConfig;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.jboss.logging.Logger;

@ApplicationScoped
public class ConnectionPoolManager {

    private static final Logger LOG = Logger.getLogger(ConnectionPoolManager.class);

    @Inject
    DatabaseConfig dbConfig;

    @Inject
    CacheConfig cacheConfig;

    private boolean initialized = false;
    private java.util.concurrent.ExecutorService executorPool;

    @PostConstruct
    void init() {
        LOG.info("Inicializando ConnectionPoolManager...");

        // Configura o pool de threads
        int threads = dbConfig.poolSize();
        executorPool = java.util.concurrent.Executors.newFixedThreadPool(threads);

        // Pre-popula o cache
        if (cacheConfig.enabled()) {
            prePopulaCache();
        }

        initialized = true;
        LOG.infof("ConnectionPoolManager inicializado com %d threads", threads);
    }

    @PreDestroy
    void destroy() {
        LOG.info("Encerrando ConnectionPoolManager...");

        if (executorPool != null && !executorPool.isShutdown()) {
            executorPool.shutdown();
            try {
                if (!executorPool.awaitTermination(30, java.util.concurrent.TimeUnit.SECONDS)) {
                    executorPool.shutdownNow();
                }
            } catch (InterruptedException e) {
                executorPool.shutdownNow();
                Thread.currentThread().interrupt();
            }
        }

        initialized = false;
        LOG.info("ConnectionPoolManager encerrado");
    }

    private void prePopulaCache() {
        LOG.info("Pre-populando cache...");
    }

    public boolean isInitialized() {
        return initialized;
    }
}
```

### Ordem de Execução

```
1. Bean é instanciado (construtor executa)
2. Dependências são injetadas (@Inject)
3. @PostConstruct é executado
4. Bean está pronto para uso
5. ... (bean em uso) ...
6. @PreDestroy é executado (container shutdown)
7. Bean é descartado
```

```java
package com.example.lifecycle;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import jakarta.enterprise.context.ApplicationScoped;
import org.jboss.logging.Logger;

@ApplicationScoped
public class LifecycleDemo {

    private static final Logger LOG = Logger.getLogger(LifecycleDemo.class);

    // 1. Construtor - executado primeiro
    public LifecycleDemo() {
        LOG.info("1. Construtor executado");
    }

    // 2. @PostConstruct - executado após injeção de dependências
    @PostConstruct
    void init() {
        LOG.info("2. @PostConstruct executado");
        // Aqui todas as dependências já foram injetadas
    }

    // 3. @PreDestroy - executado antes do bean ser destruído
    @PreDestroy
    void destroy() {
        LOG.info("3. @PreDestroy executado");
        // Cleanup de recursos
    }
}
```

### Múltiplos @PostConstruct

Se houver múltiplos métodos `@PostConstruct`, a ordem pode ser controlada com `@Priority`.

```java
package com.example.lifecycle;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.Priority;
import jakarta.enterprise.context.ApplicationScoped;
import org.jboss.logging.Logger;

@ApplicationScoped
public class MultiInitBean {

    private static final Logger LOG = Logger.getLogger(MultiInitBean.class);

    // ⚠️ Nota: CDI padrão não suporta múltiplos @PostConstruct no mesmo bean
    // A solução é usar um único método que delega para sub-métodos

    @PostConstruct
    void init() {
        initDatabase();
        initCache();
        initScheduler();
    }

    private void initDatabase() {
        LOG.info("Inicializando banco de dados...");
    }

    private void initCache() {
        LOG.info("Inicializando cache...");
    }

    private void initScheduler() {
        LOG.info("Inicializando scheduler...");
    }
}
```

## StartupEvent e ShutdownEvent

Eventos de **lifecycle da aplicação** (não do bean individual). Disparados uma única vez durante o startup/shutdown do Quarkus.

### StartupEvent

```java
package com.example.lifecycle;

import com.example.service.WarmUpService;
import com.example.service.HealthCheckService;

import io.quarkus.runtime.StartupEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;
import org.jboss.logging.Logger;

@ApplicationScoped
public class ApplicationStartupListener {

    private static final Logger LOG = Logger.getLogger(ApplicationStartupListener.class);

    @Inject
    WarmUpService warmUpService;

    @Inject
    HealthCheckService healthCheckService;

    /**
     * Executado quando o Quarkus termina de inicializar o container CDI.
     * Equivalente ao @PostConstruct, mas no nível da aplicação (não do bean).
     */
    public void onStart(@Observes StartupEvent event) {
        LOG.info("============================================");
        LOG.info("Aplicação Quarkus iniciando...");
        LOG.info("Perfil: " + io.quarkus.runtime.configuration.ProfileManager.getActiveProfile());
        LOG.info("============================================");

        // 1. Verifica saúde dos serviços dependentes
        healthCheckService.checkAll();

        // 2. Warm-up: pré-carrega caches e dados frequentes
        warmUpService.preWarm();

        // 3. Registra a instância no service discovery
        registrarInstancia();

        LOG.info("Aplicação pronta para receber requisições");
    }

    private void registrarInstancia() {
        // Registra em Consul, Eureka, etc.
    }
}
```

### ShutdownEvent

```java
package com.example.lifecycle;

import io.quarkus.runtime.ShutdownEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import org.jboss.logging.Logger;

@ApplicationScoped
public class ApplicationShutdownListener {

    private static final Logger LOG = Logger.getLogger(ApplicationShutdownListener.class);

    /**
     * Executado quando o Quarkus recebe sinal de desligamento (SIGTERM).
     * Oportunidade para cleanup gracioso.
     */
    public void onStop(@Observes ShutdownEvent event) {
        LOG.info("============================================");
        LOG.info("Aplicação Quarkus encerrando...");
        LOG.info("============================================");

        // 1. Para de aceitar novas requisições
        desregistrarDoLoadBalancer();

        // 2. Espera requisições em andamento completarem
        aguardarRequisicoesEmAndamento();

        // 3. Fecha conexões e recursos
        fecharRecursos();

        // 4. Envia métricas finais
        enviarMetricasFinais();

        LOG.info("Shutdown completo");
    }

    private void desregistrarDoLoadBalancer() {
        LOG.info("Desregistrando do load balancer...");
    }

    private void aguardarRequisicoesEmAndamento() {
        LOG.info("Aguardando requisições em andamento...");
        try {
            Thread.sleep(5000); // Grace period
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    private void fecharRecursos() {
        LOG.info("Fechando recursos...");
    }

    private void enviarMetricasFinais() {
        LOG.info("Enviando métricas finais...");
    }
}
```

### Startup Sequencial com @Priority

```java
package com.example.lifecycle;

import io.quarkus.runtime.StartupEvent;
import jakarta.annotation.Priority;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import org.jboss.logging.Logger;

/**
 * Listener de startup do banco de dados.
 * Priority 1: executa primeiro (banco antes de tudo).
 */
@ApplicationScoped
public class DatabaseStartupListener {

    private static final Logger LOG = Logger.getLogger(DatabaseStartupListener.class);

    @Priority(1) // Executa primeiro
    public void onStart(@Observes StartupEvent event) {
        LOG.info("[1/4] Verificando conexão com banco de dados...");
        verificarConexao();
        executarMigrations();
    }

    private void verificarConexao() {
        // Testa conexão
    }

    private void executarMigrations() {
        // Flyway/Liquibase migrations
    }
}
```

```java
@ApplicationScoped
public class CacheStartupListener {

    private static final Logger LOG = Logger.getLogger(CacheStartupListener.class);

    @Priority(2) // Executa segundo (após banco)
    public void onStart(@Observes StartupEvent event) {
        LOG.info("[2/4] Inicializando Redis cache...");
        conectarRedis();
        preWarmCache();
    }

    private void conectarRedis() { }
    private void preWarmCache() { }
}
```

```java
@ApplicationScoped
public class SchedulerStartupListener {

    private static final Logger LOG = Logger.getLogger(SchedulerStartupListener.class);

    @Priority(3) // Executa terceiro (após cache)
    public void onStart(@Observes StartupEvent event) {
        LOG.info("[3/4] Iniciando schedulers...");
        iniciarJobsAgendados();
    }

    private void iniciarJobsAgendados() { }
}
```

```java
@ApplicationScoped
public class WebServerStartupListener {

    private static final Logger LOG = Logger.getLogger(WebServerStartupListener.class);

    @Priority(4) // Executa por último
    public void onStart(@Observes StartupEvent event) {
        LOG.info("[4/4] Web server pronto na porta 8080");
        LOG.info("============================================");
        LOG.info("Aplicação totalmente pronta!");
        LOG.info("============================================");
    }
}
```

**Shutdown segue ordem inversa:**
```
Startup:  @Priority(1) → @Priority(2) → @Priority(3) → @Priority(4)
Shutdown: @Priority(4) → @Priority(3) → @Priority(2) → @Priority(1)
```

## @PostConstruct vs StartupEvent

| Aspecto | @PostConstruct | StartupEvent |
|---------|---------------|--------------|
| Escopo | Individual do bean | Global da aplicação |
| Quando executa | Quando o bean é criado | Quando o container CDI está pronto |
| Múltiplas execuções | Uma vez por bean | Uma vez por aplicação |
| Dependências | Já injetadas | Já injetadas |
| Uso | Inicialização do bean | Warm-up global da aplicação |
| Ordem | Não garantida (sem @Priority) | Controlada por @Priority |

### Quando usar cada um

```java
// ✅ @PostConstruct - Inicialização específica do bean
@ApplicationScoped
public class EmailService {

    @Inject MailerConfig config;
    private Session mailSession;

    @PostConstruct
    void init() {
        // Inicializa a sessão de email deste bean
        mailSession = Session.getInstance(config.getProperties());
    }
}

// ✅ StartupEvent - Warm-up global da aplicação
@ApplicationScoped
public class ApplicationWarmUp {

    @Inject CacheService cache;
    @Inject DataSource ds;

    public void onStart(@Observes StartupEvent event) {
        // Pre-popula caches globais
        cache.warmUp();
        // Verifica saúde geral
        checkHealth();
    }
}
```

## Service Bindings

Service bindings permitem que beans sejam **automaticamente registrados** e inicializados quando suas dependências estão disponíveis.

### Health Checks como Service Binding

```java
package com.example.health;

import org.eclipse.microprofile.health.HealthCheck;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Readiness;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import javax.sql.DataSource;

@Readiness
@ApplicationScoped
public class DatabaseHealthCheck implements HealthCheck {

    @Inject
    DataSource dataSource;

    @Override
    public HealthCheckResponse call() {
        try (var conn = dataSource.getConnection()) {
            if (conn.isValid(5)) {
                return HealthCheckResponse.up("Database");
            }
            return HealthCheckResponse.down("Database");
        } catch (Exception e) {
            return HealthCheckResponse.down("Database: " + e.getMessage());
        }
    }
}
```

### Startup com Service Binding (quarkus-scheduler)

```java
package com.example.scheduler;

import io.quarkus.scheduler.Scheduled;
import jakarta.enterprise.context.ApplicationScoped;
import org.jboss.logging.Logger;

@ApplicationScoped
public class TarefaAgendada {

    private static final Logger LOG = Logger.getLogger(TarefaAgendada.class);

    // Executa a cada 5 minutos
    @Scheduled(every = "5m")
    void executarLimpeza() {
        LOG.info("Executando limpeza de dados expirados...");
    }

    // Executa todo dia à meia-noite (cron)
    @Scheduled(cron = "0 0 0 * * ?")
    void gerarRelatorioDiario() {
        LOG.info("Gerando relatório diário...");
    }

    // Executa no startup e depois a cada hora
    @Scheduled(every = "1h", delayed = "0s")
    void atualizarCache() {
        LOG.info("Atualizando cache...");
    }
}
```

### Conditional Startup com @IfBuildProperty

```java
package com.example.lifecycle;

import io.quarkus.arc.IfBuildProperty;
import io.quarkus.runtime.StartupEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import org.jboss.logging.Logger;

@ApplicationScoped
@IfBuildProperty(name = "app.features.redis.enabled", stringValue = "true")
public class RedisStartupListener {

    private static final Logger LOG = Logger.getLogger(RedisStartupListener.class);

    public void onStart(@Observes StartupEvent event) {
        LOG.info("Redis está habilitado - inicializando conexão...");
        // Conecta Redis
    }
}
```

## @Recorder para Build-Time Init

`@Recorder` é um mecanismo avançado do Quarkus para executar código **durante o build** (compilação nativa ou JVM). Usado principalmente no desenvolvimento de **extensões Quarkus**.

### Conceito

```
BUILD TIME (compilação)                    RUNTIME (execução)
──────────────────────                     ──────────────────
@Recorder executa                          Código gerado pelo
e gera bytecode                            recorder é executado
    ↓                                          ↓
Class generated  ──────────────────────  Application startup
```

### Exemplo de Recorder

```java
package com.example.extension.runtime;

import io.quarkus.runtime.RuntimeValue;
import io.quarkus.runtime.annotations.Recorder;
import org.jboss.logging.Logger;

/**
 * Recorder: executa em runtime mas é configurado em build-time.
 * Usado em extensões Quarkus para inicialização otimizada.
 */
@Recorder
public class MeuExtensionRecorder {

    private static final Logger LOG = Logger.getLogger(MeuExtensionRecorder.class);

    /**
     * Cria o objeto em runtime. Este método é chamado quando a aplicação inicia.
     */
    public RuntimeValue<MeuServico> createService(MeuExtensionConfig config) {
        LOG.info("Criando MeuServico em runtime...");
        MeuServico servico = new MeuServico(config.getUrl(), config.getTimeout());
        return new RuntimeValue<>(servico);
    }

    /**
     * Registra o serviço no container CDI.
     */
    public void registerService(RuntimeValue<MeuServico> servico) {
        LOG.info("Registrando MeuServico no CDI...");
        // Registro no container ArC
    }
}
```

```java
package com.example.extension.deployment;

import io.quarkus.deployment.annotations.BuildProducer;
import io.quarkus.deployment.annotations.BuildStep;
import io.quarkus.deployment.annotations.ExecutionTime;
import io.quarkus.deployment.annotations.Record;
import io.quarkus.deployment.builditem.FeatureBuildItem;
import io.quarkus.runtime.RuntimeValue;

import com.example.extension.runtime.MeuExtensionRecorder;
import com.example.extension.runtime.MeuServico;

/**
 * Build step: executa durante a compilação para configurar a extensão.
 */
public class MeuExtensionProcessor {

    private static final String FEATURE = "meu-extension";

    @BuildStep
    FeatureBuildItem feature() {
        return new FeatureBuildItem(FEATURE);
    }

    @BuildStep
    @Record(ExecutionTime.RUNTIME_INIT)
    public RuntimeValue<MeuServico> createService(
            MeuExtensionRecorder recorder,
            MeuExtensionConfig config) {
        return recorder.createService(config);
    }

    @BuildStep
    @Record(ExecutionTime.RUNTIME_INIT)
    public void registerService(
            MeuExtensionRecorder recorder,
            RuntimeValue<MeuServico> servico) {
        recorder.registerService(servico);
    }
}
```

### Quando Usar @Recorder

**Use @Recorder quando:**
- Criando uma **extensão Quarkus** customizada
- Precisando inicializar recursos em **runtime** mas configurá-los em **build-time**
- Otimizando startup movendo trabalho para o build phase

**Não use @Recorder quando:**
- Apenas precisa de inicialização em runtime (use `StartupEvent`)
- Apenas precisa de cleanup em shutdown (use `ShutdownEvent`)
- Trabalhando em código de aplicação (não extensão)

## @Startup - Inicialização Precoce de Beans

`@Startup` força um bean a ser inicializado **imediatamente** no startup, ao invés de lazy initialization.

```java
package com.example.lifecycle;

import io.quarkus.runtime.Startup;
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import jakarta.enterprise.context.ApplicationScoped;
import org.jboss.logging.Logger;

@Startup  // Força criação imediata (não lazy)
@ApplicationScoped
public class EarlyInitService {

    private static final Logger LOG = Logger.getLogger(EarlyInitService.class);

    public EarlyInitService() {
        LOG.info("Construtor do EarlyInitService - chamado no startup por causa de @Startup");
    }

    @PostConstruct
    void init() {
        LOG.info("@PostConstruct do EarlyInitService");
    }

    @PreDestroy
    void destroy() {
        LOG.info("@PreDestroy do EarlyInitService");
    }
}
```

**Sem @Startup**, beans `@ApplicationScoped` são criados **lazy** (na primeira injeção). Com `@Startup`, são criados **eagerly** durante o startup.

```java
// SEM @Startup - bean é lazy
@ApplicationScoped
public class LazyService {
    public LazyService() {
        // Só executa quando alguém injeta este bean pela primeira vez
    }
}

// COM @Startup - bean é eager
@Startup
@ApplicationScoped
public class EagerService {
    public EagerService() {
        // Executa durante o startup, antes de qualquer requisição
    }
}
```

### @Startup com @Priority

```java
@Startup
@ApplicationScoped
@Priority(1)
public class DatabaseWarmUp {

    @PostConstruct
    void warmUp() {
        // Pré-aquece conexões com banco
    }
}

@Startup
@ApplicationScoped
@Priority(2)
public class CacheWarmUp {

    @PostConstruct
    void warmUp() {
        // Pré-aquece caches
    }
}
```

## Ordem Completa de Inicialização

```
1. BUILD TIME
   ├── Extensões processadas (@Recorder configurado)
   ├── Beans indexados pelo ArC
   └── Bytecode gerado

2. STARTUP (RUNTIME_INIT)
   ├── Container ArC inicia
   ├── Beans @Startup criados (por @Priority)
   ├── @PostConstruct de beans @Startup executados
   ├── StartupEvent disparado (observers por @Priority)
   └── HTTP server inicia (aplicação pronta)

3. RUNTIME
   ├── Beans lazy criados sob demanda
   ├── @PostConstruct executado quando bean é criado
   ├── Requisições HTTP processadas
   └── Events disparados e observados

4. SHUTDOWN
   ├── SIGTERM recebido
   ├── HTTP server para de aceitar requisições
   ├── ShutdownEvent disparado (observers por @Priority inversa)
   ├── @PreDestroy executado (por @Priority inversa)
   └── Container ArC encerrado
```

## Boas Práticas

### 1. Use StartupEvent para Warm-Up Global

```java
// ✅ MELHOR - Warm-up centralizado
@ApplicationScoped
public class ApplicationWarmUp {

    @Inject CacheService cache;
    @Inject DataSource ds;

    public void onStart(@Observes StartupEvent event) {
        cache.warmUp();    // Pre-popula caches
        ds.testConnection(); // Verifica banco
    }
}

// ❌ EVITAR - Warm-up disperso em múltiplos beans
@ApplicationScoped
public class CacheWarmUp {
    @PostConstruct void warmUp() { } // Executado quando? Lazy?
}
```

### 2. Use @Startup para Beans Críticos

```java
// ✅ Beans que precisam estar prontos antes da primeira requisição
@Startup
@ApplicationScoped
public class SecurityConfigLoader {

    @PostConstruct
    void loadSecurityConfig() {
        // Carrega roles, permissões, etc.
        // Precisa estar pronto antes de qualquer request
    }
}
```

### 3. Graceful Shutdown com ShutdownEvent

```java
// ✅ Shutdown gracioso para Kubernetes
@ApplicationScoped
public class GracefulShutdown {

    @Inject
    LoadBalancerRegistry registry;

    public void onShutdown(@Observes ShutdownEvent event) {
        // 1. Remove do load balancer
        registry.deregister();

        // 2. Espera requisições em andamento
        try {
            Thread.sleep(10000); // 10s grace period
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        // 3. Fecha recursos
        fecharRecursos();
    }

    private void fecharRecursos() {
        // Cleanup
    }
}
```

### 4. Use @Priority para Ordem Determinística

```java
// ✅ Ordem explícita e previsível
@Priority(10)  public void dbInit(@Observes StartupEvent e) { }
@Priority(20)  public void cacheInit(@Observes StartupEvent e) { }
@Priority(30)  public void schedulerInit(@Observes StartupEvent e) { }

// ❌ Ordem imprevisível sem @Priority
public void dbInit(@Observes StartupEvent e) { }
public void cacheInit(@Observes StartupEvent e) { }
public void schedulerInit(@Observes StartupEvent e) { }
```

### 5. Valide Configuração no Startup

```java
// ✅ Fail-fast no startup
@ApplicationScoped
public class StartupValidator {

    @Inject AppConfig config;

    public void validate(@Observes StartupEvent event) {
        if (config.database().url() == null) {
            throw new IllegalStateException("Database URL é obrigatório");
        }
        if (config.database().poolSize() < 1) {
            throw new IllegalStateException("Pool size deve ser >= 1");
        }
    }
}
```

## Troubleshooting

### @PostConstruct Não Está Sendo Executado

**Causa:** Bean está sendo criado manualmente (`new`) ao invés de pelo container CDI.

```java
// ❌ @PostConstruct NÃO executa
MyService service = new MyService();

// ✅ @PostConstruct executa
@Inject MyService service;
```

### StartupEvent Executado Muito Tarde

**Solução:** Use `@Startup` + `@Priority` para garantir ordem:

```java
@Startup
@ApplicationScoped
@Priority(1)
public class CriticalStartup {
    public void onStart(@Observes StartupEvent event) { }
}
```

### Bean Não Inicializado na Primeira Requisição

**Causa:** Bean é lazy e não foi injetado antes da requisição.

**Solução:** Adicione `@Startup`:

```java
@Startup  // Garante inicialização no startup
@ApplicationScoped
public class MeuService { }
```

### Recorder Não Executado

**Causa:** `@Recorder` só funciona em **extensões Quarkus**, não em código de aplicação.

**Solução:** Para aplicação normal, use `StartupEvent` ou `@PostConstruct`.

## 🔗 Relacionado

- [[00 - Quarkus Core MOC]] - Índice do Core
- [[01 - CDI e Injeção de Dependência]] - Base do lifecycle de beans
- [[03 - Events e Observers]] - StartupEvent e ShutdownEvent
- [[02 - Configuration]] - Configuração de beans
- [[04 - Extensions]] - Extensões Quarkus com @Recorder
- [[04 - Health Checks]] - Health checks como service binding
