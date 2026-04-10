# GraalVM e Native Image

> [[00 - Native e GraalVM MOC]] | [[02 - Setup e Primeiro Projeto]]

## 📖 O que é GraalVM?

VM que compila Java para **binário nativo** (AOT).

```
Java Bytecode → Native Image → Binário Linux/Mac/Windows
                  (AOT)         (sem JVM necessária)
```

## 📦 Setup

```bash
# Instalar GraalVM
sdk install java 23.1.1-graalce
sdk default java 23.1.1-graalce

# Instalar Native Image
gu install native-image

# Verificar
java -version  # GraalVM
native-image --version
```

## 🏗️ Build Native

```bash
# Maven
./mvnw package -Dnative -DskipTests

# Docker (recomendado)
./mvnw package -Dnative -Dquarkus.native.container-build=true

# Resultado
ls -lh target/*-runner
# -rwxr-xr-x  1  75MB  meu-app-1.0.0-runner

# Executar
./target/meu-app-1.0.0-runner
# Startup: ~30ms!
```

## 📊 Métricas Típicas

```
                  | Startup | RSS Memory | Binary Size
  ----------------|---------|------------|------------
  JVM (JAR)       | 1-3s    | 150-300MB  | 50-100MB
  Native Image    | 10-50ms | 20-80MB    | 50-100MB
  
  API REST simples:
    JVM:    2.5s startup, 180MB RSS
    Native: 0.03s startup, 35MB RSS
```

## 🐳 Docker Native

```dockerfile
# Build stage
FROM quay.io/quarkus/ubi-quarkus-mandrel:23.1 AS build
WORKDIR /project
COPY . .
RUN ./mvnw package -Dnative -DskipTests

# Runtime stage
FROM registry.access.redhat.com/ubi9/ubi-minimal:latest
WORKDIR /work
COPY --from=build /project/target/*-runner /app
RUN chmod 775 /app
EXPOSE 8080
USER 1001
ENTRYPOINT ["/app"]
```

```bash
docker build -f Dockerfile.native -t meu-app:native .
docker run -i --rm -p 8080:8080 meu-app:native
```

## ⚠️ Limitações

### Não Suportado (ou parcial)

| Feature | Status | Workaround |
|---------|--------|------------|
| Reflection | ⚠️ Parcial | `@RegisterForReflection` |
| Dynamic Proxy | ⚠️ Parcial | Config extra |
| JNI | ⚠️ Limitado | Evitar |
| Classloading | ❌ Não | Usar build-time |
| RMI | ❌ Não | Usar REST/gRPC |

### Código Problemático

```java
// ❌ Reflection sem registro
Class<?> clazz = Class.forName("com.example.Dynamic");

// ✅ Com registro
@RegisterForReflection
public class Dynamic { }

// ❌ ServiceLoader sem config
ServiceLoader<MyService> loader = ServiceLoader.load(MyService.class);

// ✅ Com registro
@ServiceProvider(MyService.class)
public class MyServiceImpl implements MyService { }
```

## 🔧 Reflection Config

```java
// Via annotation (recomendado)
@RegisterForReflection
public class MeuDTO {
    public String nome;
    public int idade;
}

// Via JSON (avançado)
// src/main/resources/META-INF/native-image/reflect-config.json
[
  {
    "name": "com.example.Dynamic",
    "allDeclaredFields": true,
    "allDeclaredMethods": true
  }
]
```

## 🎯 Quando Usar Native

### ✅ Ideal

- Serverless (AWS Lambda, Cloud Run)
- Containers com resource limits
- Startup crítico (scale-to-zero)
- Edge computing
- Knative serving

### ❌ Não precisa

- Long-running services
- Dev/Test environments
- Apps com muita reflection dinâmica
- Quando build time importa (native demora)

## 🎯 Boas Práticas

- Teste native cedo no ciclo
- Use container build para consistência
- Registre classes para reflection
- Evite classloading dinâmico
- Monitore memory em produção
- Use JVM para dev/test

## 🔗 Relacionado

- [[00 - Native e GraalVM MOC]]
- [[02 - Otimizações para Native]]
