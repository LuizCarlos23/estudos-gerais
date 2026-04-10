# Otimizações para Native

> [[01 - GraalVM e Native Image]] | [[00 - Native e GraalVM MOC]]

## 📖 Otimizando para Native

Melhorar **performance**, **memory** e **build time** de imagens nativas.

## ⚡ Build Time

```properties
# application.properties

# Parallel build
quarkus.native.native-image-xmx=4g

# Report build info
quarkus.native.reports.analysis.enabled=true

# Fast build (menos otimizações, mais rápido)
quarkus.native.fast-build=true
```

```bash
# Com container (recomendado)
./mvnw package -Dnative \
  -Dquarkus.native.container-build=true \
  -Dquarkus.native.container-runtime=docker

# Build time report
# Gera target/reports/native-image/native-image-build-output.json
```

## 📦 Binary Size

```bash
# Comprimir com UPX
quarkus.native.compression.enabled=true
quarkus.native.compression.level=9

# Resultado:
# Sem UPX:  75MB
# Com UPX:  25MB (-66%)
```

### Remover Unused Code

```xml
<!-- pom.xml - Tree shaking automático -->
<!-- Quarkus já remove código não usado -->
<!-- Mas extensões podem adicionar bloat -->

<!-- Evite extensions desnecessárias -->
<!-- Cada extension adiciona código ao binary -->
```

## 🧠 Memory Usage

```properties
# Runtime memory limits
quarkus.native.enable-vm-inspection=false  # true para debug

# GC choice
quarkus.native.gc=G1       # Default (balanced)
quarkus.native.gc=Serial   # Menor memory, mais lento
quarkus.native.gc=Parallel # Maior throughput
```

```bash
# Verificar memory
ps -o rss,vsz,pid,cmd -p $(pgrep meu-app)

# Docker stats
docker stats meu-container
```

## 🔧 Reflection Otimizada

```java
// Registrar só o necessário
@RegisterForReflection(targets = {MeuDTO.class, OutroDTO.class})
public class ReflectionConfig { }

// Evitar reflection em runtime
// ❌ Custo: classe.forName em loop
// ✅ Pré-registre tudo em build time

// Config programática
@BuildStep
void registerReflection(
        BuildProducer<ReflectiveClassBuildItem> reflectiveClasses) {
    reflectiveClasses.produce(
        new ReflectiveClassBuildItem(true, true, MeuDTO.class));
}
```

## 🏗️ Init Phases

```java
// Build time init (não roda em runtime)
@Recorder
public class MeuRecorder {
    
    @Record(BuildTimeInit)
    public void initBuildTime() {
        // Carrega configs pesadas uma vez no build
        CarregarDicionario();
    }
    
    @Record(RunTimeInit)
    public RuntimeValue<MeuService> createService() {
        return new RuntimeValue<>(new MeuService());
    }
}
```

## ⚠️ Problemas Comuns

### Serialização JSON

```java
// Jackson precisa de reflection
// ✅ Registre DTOs
@RegisterForReflection
public record MeuDTO(String nome, int valor) { }

// Ou use JSON-B com Quarkus (menos overhead)
```

### Dynamic Class Loading

```java
// ❌ Não funciona em native
Class<?> clazz = Class.forName(className);

// ✅ Use factory pattern
public interface Parser {
    Result parse(String input);
}

@ApplicationScoped
public class JsonParser implements Parser { }

@ApplicationScoped
public class XmlParser implements Parser { }

@ApplicationScoped
public class ParserFactory {
    @Inject
    JsonParser jsonParser;
    @Inject
    XmlParser xmlParser;
    
    public Parser get(String type) {
        return switch (type) {
            case "json" -> jsonParser;
            case "xml" -> xmlParser;
            default -> throw new IllegalArgumentException();
        };
    }
}
```

## 📊 Profiling

```bash
# Build com análise
./mvnw package -Dnative \
  -Dquarkus.native.enable-reports=true

# Reports gerados em:
# target/reports/native-image/
```

## 🎯 Checklist de Otimização

- [ ] Remova extensions não usadas
- [ ] Registre reflection explicitamente
- [ ] Use `@RegisterForReflection` em DTOs
- [ ] Evite `Class.forName` dinâmico
- [ ] Ative UPX compression
- [ ] Teste memory em produção
- [ ] Meça startup time
- [ ] Use container build para consistência

## 🔗 Relacionado

- [[01 - GraalVM e Native Image]]
- [[03 - Troubleshooting Native]]
