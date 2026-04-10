# DevMode e Hot Reload

> [[02 - Setup e Primeiro Projeto]] | [[04 - Extensions]]

## 📖 O que é DevMode?

DevMode é o modo de desenvolvimento do Quarkus com **hot reload** completo.

```bash
quarkus dev
# ou
./mvnw quarkus:dev
```

## 🔄 Como Funciona

```
Código alterado → Detecta mudança → Recompila → Reinjeta beans → Pronto
                         ↓
                   ~100-500ms
```

### O que é recarregado

- ✅ Classes Java
- ✅ HTML/CSS/JS (static resources)
- ✅ application.properties
- ✅ Templates (Qute)
- ✅ SQL migrations
- ❌ Extensions novas (precisa restart)

## 🖥️ Dev UI

Acesse `http://localhost:8080/q/dev-ui`

### Seções principais

| Seção | O que faz |
|-------|-----------|
| **Extensions** | Lista/gerencia extensions |
| **Continuous Testing** | Tests rodam ao vivo |
| **Config** | Vê todas configs ativas |
| **Logs** | Log console interativo |
| **Metrics** | Métricas da app |
| **OpenAPI** | Spec da API |

### Dev UI Actions

```
http://localhost:8080/q/dev-ui/
  ├─ io.quarkus.quarkus-vertx-http  → HTTP config
  ├─ io.quarkus.quarkus-resteasy-reactive  → Endpoints
  ├─ io.quarkus.quarkus-hibernate-orm-panache  → Entities
  └─ io.quarkus.quarkus-smallrye-openapi  → Swagger
```

## 🧪 Continuous Testing

```bash
# DevMode roda testes automaticamente
quarkus dev

# Pressione 'r' para rodar testes
# Pressione 's' para ver status
# Pressione 't' para toggle auto-run
```

### Configurar

```properties
# Habilitar/desabilitar
quarkus.test.continuous-testing=enabled

# Apenas testes afetados
quarkus.test.only-failed=false
```

## ⌨️ Comandos no Terminal

Durante `quarkus dev`:

| Tecla | Ação |
|-------|------|
| `r` | Rodar testes |
| `s` | Status dos testes |
| `t` | Toggle continuous testing |
| `o` | Abrir Dev UI |
| `h` | Help |
| `q` | Sair |

## 🔧 Debugging

### Remote Debug

```bash
# DevMode já inclui debug port 5005
# Conectar IDE no localhost:5005

# Customizar porta
export MAVEN_OPTS="-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005"
quarkus dev
```

### Breakpoints

```java
// DevMode respeita breakpoints
// Mas cuidado: hot reload pode invalidar breakpoint
// Se não funcionar, reinicie DevMode
```

## ⚡ Live Coding Pattern

```java
// 1. Altere código
@Path("/hello")
public class GreetingResource {
    @GET
    public String hello() {
        return "Hello Quarkus! v2";  // Alterou
    }
}

// 2. Salve arquivo
// 3. Quarkus detecta e recarrega (~200ms)

// 4. Request já retorna novo valor
curl http://localhost:8080/hello
# "Hello Quarkus! v2"
```

## 🐛 Troubleshooting

### Hot Reload não funciona

```bash
# 1. Verifique se está em DevMode
quarkus dev

# 2. Limpe cache
./mvnw clean quarkus:dev

# 3. Verifique logs de erro
# DevMode mostra erros de compilação no terminal
```

### Estado perdido após reload

```java
// Beans ApplicationScoped mantém estado
// Beans RequestScoped são recriados por request

// Para resetar estado, reinicie DevMode (q + quarkus dev)
```

## 🎯 Boas Práticas

- Use DevMode sempre para desenvolver
- Ative Continuous Testing
- Use Dev UI para diagnosticar
- Não dependa de estado entre reloads
- Teste Native Image periodicamente
- Use breakpoints com moderação em DevMode
- Reinicie se behavior estranho

## 🔗 Relacionado

- [[02 - Setup e Primeiro Projeto]]
- [[04 - Extensions]]
