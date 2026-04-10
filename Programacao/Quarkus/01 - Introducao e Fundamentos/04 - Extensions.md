# Extensions

> [[03 - DevMode e Hot Reload]] | [[02 - Core e Arquitetura MOC]]

## 📖 O que são Extensions?

Extensions são **módulos** que adicionam funcionalidades ao Quarkus.

```bash
# Listar extensions instaladas
quarkus ext ls

# Buscar extensions
quarkus ext search kafka

# Adicionar extension
quarkus ext add quarkus-kafka-client

# Remover
quarkus ext remove quarkus-kafka-client
```

## 📦 Categorias Principais

### Web e REST

| Extension | Artifact | Uso |
|-----------|----------|-----|
| RESTEasy Reactive | `quarkus-resteasy-reactive` | REST API |
| RESTEasy Reactive Jackson | `quarkus-resteasy-reactive-jackson` | JSON serialization |
| OpenAPI | `quarkus-smallrye-openapi` | API docs |
| Qute | `quarkus-qute` | Templates |
| WebSockets | `quarkus-websockets` | WebSocket server |
| Vert.x | `quarkus-vertx` | Reativo |

### Persistência

| Extension | Artifact | Uso |
|-----------|----------|-----|
| Hibernate ORM Panache | `quarkus-hibernate-orm-panache` | JPA simplificado |
| JDBC PostgreSQL | `quarkus-jdbc-postgresql` | Driver PG |
| JDBC MySQL | `quarkus-jdbc-mysql` | Driver MySQL |
| Flyway | `quarkus-flyway` | Migrações DB |
| Hibernate Reactive | `quarkus-hibernate-reactive` | JPA reativo |
| MongoDB | `quarkus-mongodb-panache` | MongoDB |
| Redis Client | `quarkus-redis-client` | Redis |

### Mensageria

| Extension | Artifact | Uso |
|-----------|----------|-----|
| Kafka Client | `quarkus-kafka-client` | Kafka |
| Reactive Messaging | `quarkus-smallrye-reactive-messaging` | Streams |
| AMQP | `quarkus-smallrye-reactive-messaging-amqp` | RabbitMQ |
| Kafka Streams | `quarkus-kafka-streams` | Stream processing |

### Segurança

| Extension | Artifact | Uso |
|-----------|----------|-----|
| OIDC | `quarkus-oidc` | OpenID Connect |
| JWT | `quarkus-smallrye-jwt` | JWT tokens |
| Keycloak AuthZ | `quarkus-keycloak-authorization` | Keycloak |

### Cloud e Observabilidade

| Extension | Artifact | Uso |
|-----------|----------|-----|
| Kubernetes | `quarkus-kubernetes` | K8s manifests |
| Docker | `quarkus-container-image-docker` | Docker build |
| Micrometer | `quarkus-micrometer` | Métricas |
| OpenTelemetry | `quarkus-opentelemetry` | Tracing |
| Scheduler | `quarkus-scheduler` | Cron jobs |

## 🏗️ Criando Projeto com Extensions

```bash
# Via CLI
quarkus create app com.example:meu-projeto \
  --extension=resteasy-reactive,hibernate-orm-panache,jdbc-postgresql,smallrye-openapi

# Via Maven
mvn io.quarkus.platform:quarkus-maven-plugin:create \
  -Dextensions="resteasy-reactive,hibernate-orm-panache,jdbc-postgresql"

# Via pom.xml
```

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-resteasy-reactive</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm-panache</artifactId>
</dependency>
```

## 🔧 Extension Customizada

```java
// Criando uma extension simples
@Recorder
public class MeuRecorder {
    @Record(RUNTIME_INIT)
    public RuntimeValue<MeuService> createService() {
        return new RuntimeValue<>(new MeuService());
    }
}

@BuildStep
public void build(BuildProducer<FeatureBuildItem> feature,
                  BuildProducer<BeanContainerBuildItem> beans) {
    feature.produce(new FeatureBuildItem("meu-feature"));
}
```

## 📋 Extensions Populares para Microservice

```bash
# REST API completa
quarkus ext add resteasy-reactive
quarkus ext add resteasy-reactive-jackson
quarkus ext add smallrye-openapi
quarkus ext add smallrye-health
quarkus ext add micrometer

# Com persistência
quarkus ext add hibernate-orm-panache
quarkus ext add jdbc-postgresql
quarkus ext add flyway

# Com segurança
quarkus ext add smallrye-jwt
quarkus ext add smallrye-jwt-build

# Com mensageria
quarkus ext add smallrye-reactive-messaging
quarkus ext add smallrye-reactive-messaging-kafka
```

## 🔍 Dev UI para Extensions

```
http://localhost:8080/q/dev-ui/

Cada extension adiciona cards no Dev UI:
- Hibernate Panache → Entity browser
- OpenAPI → Swagger UI
- Flyway → Migration status
- Kafka → Topics e mensagens
- Scheduler → Jobs agendados
```

## ⚠️ Compatibilidade

```
Quarkus 3.x:
  ✅ Java 17+
  ✅ Jakarta EE 10
  ✅ Extensions "quarkus-3" compatíveis
  ❌ Extensions Quarkus 2.x (precisa migration)

Verificar compatibilidade:
https://code.quarkus.io/
```

## 🎯 Boas Práticas

- Adicione extensions conforme necessidade (não todas)
- Use `quarkus ext ls` para auditar
- Verifique compatibilidade antes de adicionar
- Teste Native Image após adicionar extensions
- Nem toda extension suporta Native
- Use Dev Services para testar extensions de infra

## 🔗 Relacionado

- [[03 - DevMode e Hot Reload]]
- [[02 - Setup e Primeiro Projeto]]
- [[01 - CDI e Injeção de Dependência]]
