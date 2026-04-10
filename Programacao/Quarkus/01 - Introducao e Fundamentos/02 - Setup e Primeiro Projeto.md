# Setup e Primeiro Projeto

> [[01 - O que é Quarkus]] | [[03 - DevMode e Hot Reload]]

## 📖 Pré-requisitos

```bash
# Java 17+ (recomendado 21)
java -version

# Maven 3.9+ ou Gradle 8+
mvn -version

# IDE: IntelliJ (recomendado) ou VS Code
```

## 🚀 Criando o Primeiro Projeto

### Via Code Quarkus (Web)

```
https://code.quarkus.io/

1. Selecione extensions: RESTEasy Reactive
2. Generate (baixa ZIP)
3. Extrair e abrir na IDE
```

### Via CLI

```bash
# Instalar Quarkus CLI
curl -Ls https://sh.jbang.dev | bash -s - app setup quarkus
quarkus --version

# Criar projeto
quarkus create app com.example:meu-projeto \
  --extension=resteasy-reactive,hibernate-orm-panache,jdbc-postgresql

cd meu-projeto
```

### Via Maven

```bash
mvn io.quarkus.platform:quarkus-maven-plugin:3.9.0:create \
    -DprojectGroupId=com.example \
    -DprojectArtifactId=meu-projeto \
    -Dextensions="resteasy-reactive"

cd meu-projeto
```

## 📁 Estrutura do Projeto

```
meu-projeto/
├─ src/
│  ├─ main/
│  │  ├─ java/
│  │  │  └─ com/example/
│  │  │     ├─ GreetingResource.java    # REST endpoint
│  │  │     └─ GreetingService.java     # Service
│  │  └─ resources/
│  │     ├─ application.properties      # Config
│  │     └─ META-INF/
│  │        └─ resources/
│  │           └─ index.html           # Static files
│  └─ test/
│     └─ java/
│        └─ com/example/
│           └─ GreetingResourceTest.java
├─ pom.xml
├─ Dockerfile                          # JVM mode
├─ Dockerfile.native                   # Native mode
└─ README.md
```

## 📝 Primeiro Endpoint

```java
package com.example;

import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;

@Path("/hello")
public class GreetingResource {

    @GET
    @Produces(MediaType.TEXT_PLAIN)
    public String hello() {
        return "Hello Quarkus!";
    }

    @GET
    @Path("/{name}")
    @Produces(MediaType.TEXT_PLAIN)
    public String helloName(String name) {
        return "Hello, " + name + "!";
    }
}
```

## 🔧 application.properties

```properties
# Server
quarkus.http.port=8080
quarkus.http.host=0.0.0.0

# Application
quarkus.application.name=meu-projeto
quarkus.application.version=1.0.0

# Banner
quarkus.banner.path=banner.txt

# Profile-specific
%dev.quarkus.http.port=8080
%test.quarkus.http.port=8081
%prod.quarkus.http.port=80
```

## ▶️ Executando

```bash
# DevMode (hot reload)
quarkus dev
# ou
./mvnw quarkus:dev

# Build e run em JVM
./mvnw package
java -jar target/quarkus-app/quarkus-run.jar

# Native (requer GraalVM)
./mvnw package -Dnative
./target/meu-projeto-1.0.0-runner
```

## 🧪 Testando

```java
package com.example;

import io.quarkus.test.junit.QuarkusTest;
import io.restassured.http.ContentType;
import org.junit.jupiter.api.Test;

import static io.restassured.RestAssured.given;
import static org.hamcrest.CoreMatchers.is;

@QuarkusTest
class GreetingResourceTest {

    @Test
    void testHelloEndpoint() {
        given()
            .when().get("/hello")
            .then()
            .statusCode(200)
            .body(is("Hello Quarkus!"));
    }

    @Test
    void testHelloNameEndpoint() {
        given()
            .when().get("/hello/João")
            .then()
            .statusCode(200)
            .body(is("Hello, João!"));
    }
}
```

## 🐳 Docker

### JVM Mode

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /work
COPY target/quarkus-app/lib/ lib/
COPY target/quarkus-app/*.jar app.jar
COPY target/quarkus-app/app/ app/
COPY target/quarkus-app/quarkus/ quarkus/
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Multi-stage (Native)

```dockerfile
# Build stage
FROM quay.io/quarkus/ubi-quarkus-mandrel:23.1 AS build
WORKDIR /project
COPY . .
RUN ./mvnw package -Dnative -DskipTests

# Runtime stage
FROM registry.access.redhat.com/ubi9/ubi-minimal
WORKDIR /work
COPY --from=build /project/target/*-runner /app
RUN chmod 775 /app
EXPOSE 8080
ENTRYPOINT ["/app"]
```

```bash
# Build e run
docker build -f Dockerfile.native -t meu-projeto .
docker run -i --rm -p 8080:8080 meu-projeto
```

## 🔗 Quarkus Dev Services

Quarkus **inicia containers automaticamente** em DevMode:

```properties
# Sem configurar nada, Dev Services sobe:
# - PostgreSQL (se extension jdbc-postgresql)
# - Kafka (se extension kafka)
# - Redis (se extension redis)

# Desabilitar
quarkus.devservices.enabled=false
```

## 🎯 Boas Práticas

- Use Quarkus CLI para productivity
- Sempre use DevMode para desenvolver
- Adicione extensions conforme necessidade
- Teste com `@QuarkusTest`
- Use profiles (%dev, %test, %prod)
- Configure CI/CD desde o início
- Use Dev Services para evitar mocks

## 🔗 Relacionado

- [[01 - O que é Quarkus]]
- [[03 - DevMode e Hot Reload]]
- [[04 - Extensions]]
