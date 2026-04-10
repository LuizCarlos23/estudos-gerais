# Troubleshooting Native

> [[01 - GraalVM e Native Image]] | [[02 - Otimizações para Native]]

## 🐛 Problemas Comuns

### Build Falha

```
Error: com.oracle.svm.core.util.UserError$UserException:
Unsupported features in 3 methods
```

**Causa**: Código não suportado pelo Substrate VM.

```bash
# Ver detalhes do erro
./mvnw package -Dnative -X 2>&1 | tee native-build.log

# Buscar por "Unsupported"
grep -i "unsupported" native-build.log
```

**Solução**:

```java
// 1. Reflection sem registro
// ❌
Class<?> clazz = Class.forName("com.example.Dynamic");

// ✅
@RegisterForReflection
public class Dynamic { }

// 2. ServiceLoader sem config
// ❌
ServiceLoader<MyService> loader = ServiceLoader.load(MyService.class);

// ✅
@RegisterForServiceLoading
public class MyServiceImpl implements MyService { }

// 3. JNI
// ❌
System.loadLibrary("native-lib");

// ✅ Use JNA ou JNI configurado
```

### Runtime: Class Not Found

```
Error: com.oracle.svm.core.jdk.UnsupportedFeatureError:
Unsupported method java.lang.Class.forName(String)
```

**Solução**:

```json
// META-INF/native-image/reflect-config.json
[
  {
    "name": "com.example.Dynamic",
    "allDeclaredFields": true,
    "allDeclaredMethods": true,
    "allDeclaredConstructors": true
  }
]
```

```java
// Ou via annotation
@RegisterForReflection
public class Dynamic { }
```

### Runtime: No Constructor Found

```
Error: java.lang.InstantiationException:
No default constructor for class com.example.MyClass
```

**Solução**:

```json
// META-INF/native-image/reflect-config.json
[
  {
    "name": "com.example.MyClass",
    "allDeclaredConstructors": true,
    "methods": [
      { "name": "<init>", "parameterTypes": [] }
    ]
  }
]
```

### Runtime: Resource Not Found

```
Error: java.io.FileNotFoundException:
Resource not found: config.properties
```

**Solução**:

```json
// META-INF/native-image/resource-config.json
{
  "resources": {
    "includes": [
      { "pattern": ".*\\.properties$" },
      { "pattern": ".*\\.xml$" },
      { "pattern": ".*\\.txt$" }
    ]
  }
}
```

```java
// Ou via Quarkus
@BuildStep
void registerResources(
        BuildProducer<NativeImageResourceBuildItem> resources) {
    resources.produce(new NativeImageResourceBuildItem(
        "config.properties",
        "templates/email.html"
    ));
}
```

## 🔍 Debugging Native

### Verificar o que foi incluído

```bash
# List classes no binary
nm meu-app-runner | grep MyClass

# Verificar symbols
objdump -t meu-app-runner | grep MyMethod
```

### Native Image Agent

```bash
# Rodar app com agent para gerar configs
java -agentlib:native-image-agent=config-output-dir=/tmp/native-config/ \
  -jar target/quarkus-app/quarkus-run.jar

# Testar todas as features
curl http://localhost:8080/api/usuarios
curl http://localhost:8080/api/pedidos

# Copiar configs gerados para projeto
cp /tmp/native-config/*.json \
  src/main/resources/META-INF/native-image/
```

### Tracing em Runtime

```bash
# Verificar logs do Substrate VM
./meu-app-runner -Xlog:svm=info

# Ver memory
./meu-app-runner -XX:+PrintGC
```

## 📋 Extensions Problemáticas

| Extension | Problema | Solução |
|-----------|----------|---------|
| `quarkus-kafka` | Reflection nos serializers | Config automática |
| `quarkus-hibernate` | Proxies dinâmicos | Funciona OK |
| `quarkus-jackson` | Serialização | `@RegisterForReflection` |
| `quarkus-mailer` | Resource loading | Funciona OK |
| `quarkus-scheduler` | Thread creation | Funciona OK |
| Custom JNI | Platform-specific | Build por platform |

## 🔧 Config Automática

```xml
<!-- Quarkus gera configs automaticamente para extensions oficiais -->
<!-- Mas para código custom, precisa manual -->

<!-- Gerar automaticamente -->
<plugin>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-maven-plugin</artifactId>
    <configuration>
        <nativeImageXmx>4g</nativeImageXmx>
        <enableReports>true</enableReports>
    </configuration>
</plugin>
```

## 🎯 Checklist de Troubleshooting

1. [ ] Build falhou? → Veja logs com `-X`
2. [ ] `Class.forName`? → Use `@RegisterForReflection`
3. [ ] Resource missing? → Adicione ao `resource-config.json`
4. [ ] Constructor error? → Registre constructors
5. [ ] ServiceLoader? → `@RegisterForServiceLoading`
6. [ ] Still failing? → Use Native Image Agent
7. [ ] Memory alta? → Troque GC para Serial
8. [ ] Binary grande? → Ative UPX compression

## 🔗 Relacionado

- [[01 - GraalVM e Native Image]]
- [[02 - Otimizações para Native]]
