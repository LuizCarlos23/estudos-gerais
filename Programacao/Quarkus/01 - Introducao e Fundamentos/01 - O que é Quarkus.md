# O que é Quarkus

> [[00 - Quarkus MOC]] | [[02 - Setup e Primeiro Projeto]]

## 📖 Definição

Quarkus é um framework Java **cloud-native** projetado para **containers** e **serverless**.

```
"Supersonic Subatomic Java"
- Startup em milissegundos
- Memory footprint mínimo
- Compilação nativa via GraalVM
```

## 🆚 Quarkus vs Spring Boot

| Aspecto | Quarkus | Spring Boot |
|---------|---------|-------------|
| Startup | ~10-100ms | ~2-10s |
| Memory | ~30-100MB | ~200-500MB |
| Native Image | ✅ Primeira classe | ✅ (experimental) |
| DevMode | Hot reload completo | DevTools (limitado) |
| Build time | Compile-time DI | Runtime DI |
| Curva de aprendizado | Média ( CDI ) | Baixa |
| Ecossistema | Extensões | Imenso |

## 🏗️ Arquitetura

### Compile-Time DI

```java
// Spring Boot: resolve dependencies em runtime
// Quarkus: resolve em compile-time (mais rápido)

@ApplicationScoped
public class GreetingService {
    public String greet(String name) {
        return "Hello, " + name;
    }
}

// Quarkus gera bytecode otimizado durante o build
// Sem reflection overhead em runtime
```

### Build Steps

```
Código Fonte → Augment (build) → Bytecode Otimizado → Native/JAR
                    ↓
            Extensions processadas
            Beans resolvidos
            Unused code removido
```

## 📊 Performance Comparação

```
Startup Time (Hello World REST):
  Quarkus JVM:    ~1.5s
  Quarkus Native: ~0.03s (30ms)
  Spring Boot:    ~4.0s
  Micronaut:      ~1.2s

Memory (RSS):
  Quarkus Native: ~25MB
  Quarkus JVM:    ~130MB
  Spring Boot:    ~350MB
```

## 🎯 Quando Usar

### ✅ Ideal para

- Microservices em Kubernetes
- Serverless (AWS Lambda, Azure Functions)
- Funções como serviço (FaaS)
- APIs de baixa latência
- Edge computing
- Service Mesh (Istio, Linkerd)

### ❌ Menos ideal

- Monolitos tradicionais
- Aplicações desktop
- Onde startup time não importa
- Times sem experiência em CDI

## 🧩 Ecossistema

### Extensions Oficiais

| Categoria | Exemplos |
|-----------|----------|
| Web | RESTEasy, Undertow, Vert.x |
| Data | Hibernate, MongoDB, Redis |
| Messaging | Kafka, AMQP, RabbitMQ |
| Security | OIDC, JWT, Keycloak |
| Cloud | Kubernetes, Docker, Consul |
| Observability | Micrometer, OpenTelemetry |

### Stack Tecnológica

```
Quarkus Core
  ├─ CDI (ArC) - Dependency Injection
  ├─ RESTEasy JAX-RS - REST API
  ├─ Hibernate ORM - Persistência
  ├─ SmallRye - MicroProfile
  ├─ Vert.x - Reativo
  └─ Netty - Network I/O
```

## 📋 MicroProfile

Quarkus implementa **Eclipse MicroProfile**:

```java
// Configuração
@ConfigProperty(name = "greeting.message", defaultValue = "Hello")
String message;

// Health Check
@Liveness
public class AppLiveness implements HealthCheck {
    public HealthCall call() {
        return HealthCheck.up().addData("version", "1.0");
    }
}

// Metrics
@Counted(name = "helloCount", description = "Count hello calls")
@Timed(name = "helloTimer", description = "Time hello calls")
public String hello() { return "Hello"; }

// Fault Tolerance
@Retry(maxRetries = 3)
@CircuitBreaker(requestVolumeThreshold = 10)
@Timeout(1000)
public String callService() { ... }
```

## 🗺️ História

```
2018: Anunciado por Red Hat (Jason Greene)
2019: 1.0 release
2020: 1.x maturidade
2022: Quarkus 2.x
2023: Quarkus 3.x (Jakarta EE 10)
```

### Versões

| Versão | Destaque |
|--------|----------|
| 1.x | Primeiras releases, Hibernate Panache |
| 2.x | Dev UI, Continuous Testing |
| **3.x** | **Jakarta EE 10, JDK 17+, Native melhorado** |

## 🎯 Boas Práticas

- Use Quarkus 3.x (Jakarta EE)
- Java 17+ como mínimo
- Prefira extensions oficiais
- Use DevMode para desenvolvimento
- Teste Native Image cedo no ciclo
- Monitore memory/CPU em produção

## 🔗 Relacionado

- [[02 - Setup e Primeiro Projeto]]
- [[Java MOC]]
- [[01 - CDI e Injeção de Dependência]]
