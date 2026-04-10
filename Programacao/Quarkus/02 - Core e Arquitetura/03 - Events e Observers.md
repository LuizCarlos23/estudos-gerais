# Events e Observers no Quarkus

> 💻 [[00 - Quarkus Core MOC]] | [[00 - Quarkus MOC]]

O sistema de eventos do Quarkus é baseado no padrão **Observer** do CDI. Permite comunicação **loose coupling** entre componentes: emissores (fire) não precisam conhecer os receptores (observe). Isso facilita extensibilidade, testabilidade e separação de responsabilidades.

## Fundamentos do Padrão Observer

```
Emitter --fire--> Event<T> --> Observer com @Observes
```

- **Emitter**: Componente que dispara o evento (`Event<T>.fire()`)
- **Event**: Objeto transportado entre emitter e observers
- **Observer**: Componente que reage ao evento (`@Observes`)

## @Observes - Observador Síncrono

O observer é executado **na mesma thread** do emissor, **sincronamente**.

```java
package com.example.event;

// Event record (imutável)
public record UsuarioCriadoEvent(
    Long usuarioId,
    String nome,
    String email,
    java.time.Instant criadoEm
) {}
```

```java
package com.example.emitter;

import com.example.event.UsuarioCriadoEvent;
import jakarta.enterprise.event.Event;
import jakarta.inject.Inject;
import jakarta.enterprise.context.ApplicationScoped;
import java.time.Instant;

@ApplicationScoped
public class UsuarioService {

    @Inject
    Event<UsuarioCriadoEvent> eventoUsuarioCriado; // CDI injeta o emitter

    public void criarUsuario(String nome, String email) {
        // 1. Lógica de negócio
        Long usuarioId = salvarNoBanco(nome, email);

        // 2. Dispara o evento (síncrono)
        eventoUsuarioCriado.fire(new UsuarioCriadoEvent(
            usuarioId, nome, email, Instant.now()
        ));

        // 3. Todos os observers já foram executados neste ponto
    }

    private Long salvarNoBanco(String nome, String email) {
        // Simulação
        return 1L;
    }
}
```

```java
package com.example.observer;

import com.example.event.UsuarioCriadoEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import org.jboss.logging.Logger;

@ApplicationScoped
public class EmailNotificacaoObserver {

    private static final Logger LOG = Logger.getLogger(EmailNotificacaoObserver.class);

    // @Observes síncrono - executado na mesma thread do emissor
    public void onUsuarioCriado(@Observes UsuarioCriadoEvent evento) {
        LOG.infof("Enviando email de boas-vindas para: %s", evento.email());
        enviarEmailBoasVindas(evento.email(), evento.nome());
    }

    private void enviarEmailBoasVindas(String email, String nome) {
        // Lógica de envio de email
        LOG.infof("Email enviado para %s (%s)", email, nome);
    }
}
```

```java
// Múltiplos observers para o mesmo evento
package com.example.observer;

import com.example.event.UsuarioCriadoEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import org.jboss.logging.Logger;

@ApplicationScoped
public class AuditObserver {

    private static final Logger LOG = Logger.getLogger(AuditObserver.class);

    public void onUsuarioCriado(@Observes UsuarioCriadoEvent evento) {
        LOG.infof("[AUDIT] Usuário criado: id=%d, nome=%s", evento.usuarioId(), evento.nome());
        // Salva log de auditoria
    }
}
```

```java
// Outro observer para o mesmo evento
package com.example.observer;

import com.example.event.UsuarioCriadoEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import org.jboss.logging.Logger;

@ApplicationScoped
public class CacheObserver {

    private static final Logger LOG = Logger.getLogger(CacheObserver.class);

    public void onUsuarioCriado(@Observes UsuarioCriadoEvent evento) {
        LOG.infof("[CACHE] Invalidando cache para usuário: %d", evento.usuarioId());
        // Invalida cache relacionado
    }
}
```

**Ordem de execução:** Quando há múltiplos observers, a ordem **não é garantida** por padrão. Para controlar a ordem, use `@Priority`.

```java
import jakarta.annotation.Priority;

@ApplicationScoped
public class EmailNotificacaoObserver {

    @Priority(100) // Executa primeiro (menor número = maior prioridade)
    public void onUsuarioCriado(@Observes UsuarioCriadoEvent evento) {
        // ...
    }
}
```

## @ObservesAsync - Observador Assíncrono

O observer é executado em uma **thread separada**, **assincronamente**. O emissor não espera o observer terminar.

```java
package com.example.observer;

import com.example.event.UsuarioCriadoEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.ObservesAsync;
import org.jboss.logging.Logger;

@ApplicationScoped
public class EmailNotificacaoAsyncObserver {

    private static final Logger LOG = Logger.getLogger(EmailNotificacaoAsyncObserver.class);

    // @ObservesAsync - executado em thread separada
    public void onUsuarioCriadoAsync(@ObservesAsync UsuarioCriadoEvent evento) {
        LOG.infof("[ASYNC] Enviando email assíncrono para: %s", evento.email());
        enviarEmailBoasVindas(evento.email(), evento.nome());
    }

    private void enviarEmailBoasVindas(String email, String nome) {
        // Simula delay de envio
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        LOG.infof("[ASYNC] Email enviado para %s", email);
    }
}
```

```java
// No emitter - uso de CompletableFuture para assíncrono
package com.example.emitter;

import com.example.event.UsuarioCriadoEvent;
import jakarta.enterprise.event.Event;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionStage;

@ApplicationScoped
public class UsuarioServiceAsync {

    @Inject
    Event<UsuarioCriadoEvent> eventoUsuarioCriado;

    public void criarUsuarioAsync(String nome, String email) {
        Long usuarioId = salvarNoBanco(nome, email);

        // fireAsync retorna CompletionStage (não espera observers)
        CompletionStage<UsuarioCriadoEvent> future = eventoUsuarioCriado.fireAsync(
            new UsuarioCriadoEvent(usuarioId, nome, email, java.time.Instant.now())
        );

        future.whenComplete((evento, erro) -> {
            if (erro != null) {
                System.err.println("Erro nos observers assíncronos: " + erro.getMessage());
            } else {
                System.out.println("Todos os observers assíncronos completaram");
            }
        });

        // Método continua sem esperar pelos observers
        System.out.println("Usuário criado - método continua execução");
    }

    private Long salvarNoBanco(String nome, String email) {
        return 1L;
    }
}
```

**Diferenças entre síncrono e assíncrono:**

| Aspecto | @Observes (Síncrono) | @ObservesAsync (Assíncrono) |
|---------|---------------------|---------------------------|
| Thread | Mesma thread do emissor | Thread separada |
| Blocking | Emitter espera observers | Emitter não espera |
| Erros | Propagados ao emissor | Isolados no observer |
| Performance | Mais lento (espera todos) | Mais rápido (não espera) |
| Order | Garantida (sequencial) | Não garantida (paralelo) |
| Use case | Validações, auditoria síncrona | Emails, notificações, cache |

## Event Qualifiers

Qualificadores permitem **filtrar** quais observers recebem um evento específico.

### Definindo Qualificadores

```java
package com.example.qualifier;

import jakarta.inject.Qualifier;
import java.lang.annotation.Retention;
import java.lang.annotation.Target;
import static java.lang.annotation.ElementType.*;
import static java.lang.annotation.RetentionPolicy.RUNTIME;

@Qualifier
@Retention(RUNTIME)
@Target({FIELD, TYPE, METHOD, PARAMETER})
public @interface EmailNotificacao {
}
```

```java
package com.example.qualifier;

import jakarta.inject.Qualifier;
import java.lang.annotation.Retention;
import java.lang.annotation.Target;
import static java.lang.annotation.ElementType.*;
import static java.lang.annotation.RetentionPolicy.RUNTIME;

@Qualifier
@Retention(RUNTIME)
@Target({FIELD, TYPE, METHOD, PARAMETER})
public @interface AuditEvent {
}
```

```java
package com.example.qualifier;

import jakarta.inject.Qualifier;
import java.lang.annotation.Retention;
import java.lang.annotation.Target;
import static java.lang.annotation.ElementType.*;
import static java.lang.annotation.RetentionPolicy.RUNTIME;

@Qualifier
@Retention(RUNTIME)
@Target({FIELD, TYPE, METHOD, PARAMETER})
public @interface Prioridade {
    String value() default "NORMAL"; // BAIXA, NORMAL, ALTA, URGENTE
}
```

### Usando Qualificadores

```java
// Evento com múltiplos tipos
package com.example.event;

public record NotificacaoEvent(
    String tipo,
    String mensagem,
    String destinatario
) {}
```

```java
// Emitter com qualificadores
package com.example.emitter;

import com.example.event.NotificacaoEvent;
import com.example.qualifier.EmailNotificacao;
import com.example.qualifier.AuditEvent;

import jakarta.enterprise.event.Event;
import jakarta.inject.Inject;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class NotificacaoService {

    @Inject
    @EmailNotificacao
    Event<NotificacaoEvent> emailEvent; // Só observers com @EmailNotificacao recebem

    @Inject
    @AuditEvent
    Event<NotificacaoEvent> auditEvent; // Só observers com @AuditEvent recebem

    @Inject
    Event<NotificacaoEvent> genericEvent; // Todos os observers sem qualificador recebem

    public void enviarNotificacao(String mensagem, String destinatario) {
        NotificacaoEvent evento = new NotificacaoEvent("EMAIL", mensagem, destinatario);

        emailEvent.fire(evento);   // Dispara apenas para @EmailNotificacao observers
        auditEvent.fire(evento);   // Dispara apenas para @AuditEvent observers
        genericEvent.fire(evento); // Dispara para observers sem qualificador
    }
}
```

```java
// Observers com qualificadores
package com.example.observer;

import com.example.event.NotificacaoEvent;
import com.example.qualifier.EmailNotificacao;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import org.jboss.logging.Logger;

@ApplicationScoped
public class EmailObserver {

    private static final Logger LOG = Logger.getLogger(EmailObserver.class);

    // Só recebe eventos com @EmailNotificacao
    public void onNotificacao(@Observes @EmailNotificacao NotificacaoEvent evento) {
        LOG.infof("[EMAIL] Enviando para %s: %s", evento.destinatario(), evento.mensagem());
    }
}
```

```java
package com.example.observer;

import com.example.event.NotificacaoEvent;
import com.example.qualifier.AuditEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import org.jboss.logging.Logger;

@ApplicationScoped
public class AuditObserver {

    private static final Logger LOG = Logger.getLogger(AuditObserver.class);

    // Só recebe eventos com @AuditEvent
    public void onAudit(@Observes @AuditEvent NotificacaoEvent evento) {
        LOG.infof("[AUDIT] Notificação enviada para %s: %s",
            evento.destinatario(), evento.mensagem());
    }
}
```

### Qualificador Dinâmico

```java
package com.example.emitter;

import com.example.event.PedidoEvent;
import com.example.qualifier.Prioridade;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Event;
import jakarta.enterprise.util.AnnotationLiteral;
import jakarta.inject.Inject;

@ApplicationScoped
public class PedidoService {

    @Inject
    Event<PedidoEvent> pedidoEvent;

    public void criarPedidoComPrioridade(Long pedidoId, String prioridade) {
        PedidoEvent evento = new PedidoEvent(pedidoId, "CRIADO", prioridade);

        // Qualificador dinâmico baseado em valor runtime
        pedidoEvent.select(new AnnotationLiteral<Prioridade>() {
            @Override
            public String value() {
                return prioridade;
            }
        }).fire(evento);
    }
}
```

## Eventos Transacionais

Eventos transacionais são disparados **em fases específicas da transação**. Muito útil para garantir que um evento só seja processado se a transação for bem-sucedida.

**Requisito:** Extensão `quarkus-narayana-jta` (incluída automaticamente com `quarkus-hibernate-orm`).

### TransactionPhase

```java
package com.example.event;

public record PedidoFinalizadoEvent(
    Long pedidoId,
    Double total,
    String clienteEmail
) {}
```

```java
package com.example.service;

import com.example.event.PedidoFinalizadoEvent;
import io.quarkus.hibernate.orm.panache.PanacheEntity;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Event;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class PedidoService {

    @Inject
    Event<PedidoFinalizadoEvent> eventoPedidoFinalizado;

    @Transactional
    public void finalizarPedido(Long pedidoId) {
        // 1. Atualiza pedido no banco
        Pedido pedido = Pedido.findById(pedidoId);
        pedido.status = "FINALIZADO";
        pedido.persist();

        // 2. Dispara evento - será entregue na fase AFTER_SUCCESS
        eventoPedidoFinalizado.fire(
            new PedidoFinalizadoEvent(pedidoId, pedido.total, pedido.clienteEmail)
        );

        // Se a transação falhar após este ponto, o evento NÃO será entregue
    }
}
```

```java
package com.example.observer;

import com.example.event.PedidoFinalizadoEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.enterprise.event.TransactionPhase;
import org.jboss.logging.Logger;

@ApplicationScoped
public class PedidoObserver {

    private static final Logger LOG = Logger.getLogger(PedidoObserver.class);

    // AFTER_SUCCESS - executado APÓS a transação ser commitada com sucesso
    // Se a transação fizer rollback, este observer NÃO é executado
    public void onPedidoFinalizado(
            @Observes(during = TransactionPhase.AFTER_SUCCESS) PedidoFinalizadoEvent evento) {
        LOG.infof("[AFTER_SUCCESS] Pedido %d finalizado - enviando confirmação para %s",
            evento.pedidoId(), evento.clienteEmail());
        enviarConfirmacao(evento.clienteEmail(), evento.pedidoId());
    }

    // AFTER_FAILURE - executado APÓS a transação falhar (rollback)
    public void onPedidoFalhou(
            @Observes(during = TransactionPhase.AFTER_FAILURE) PedidoFinalizadoEvent evento) {
        LOG.infof("[AFTER_FAILURE] Pedido %d falhou - notificando equipe", evento.pedidoId());
        notificarEquipe(evento.pedidoId());
    }

    // BEFORE_COMPLETION - executado ANTES do commit (ainda dentro da transação)
    public void beforeCommit(
            @Observes(during = TransactionPhase.BEFORE_COMPLETION) PedidoFinalizadoEvent evento) {
        LOG.infof("[BEFORE_COMPLETION] Preparando para commit do pedido %d", evento.pedidoId());
    }

    private void enviarConfirmacao(String email, Long pedidoId) {
        // Envia email de confirmação (só se transação foi commitada)
    }

    private void notificarEquipe(Long pedidoId) {
        // Notifica equipe sobre falha
    }
}
```

### Todas as TransactionPhases

```java
public enum TransactionPhase {
    BEFORE_COMPLETION,  // Antes do commit (dentro da transação)
    AFTER_COMPLETION,   // Após o commit (independente de sucesso ou falha)
    AFTER_SUCCESS,      // Após commit com sucesso
    AFTER_FAILURE,      // Após rollback da transação
    IN_PROGRESS         // Imediatamente (default, equivalente a sem fase)
}
```

### Exemplo Prático: Auditoria com Eventos Transacionais

```java
package com.example.event;

import jakarta.inject.Qualifier;
import java.lang.annotation.Retention;
import java.lang.annotation.Target;
import static java.lang.annotation.ElementType.*;
import static java.lang.annotation.RetentionPolicy.RUNTIME;

@Qualifier
@Retention(RUNTIME)
@Target({FIELD, TYPE, METHOD, PARAMETER})
public @interface Auditoria {
}
```

```java
package com.example.service;

import com.example.event.Auditoria;
import jakarta.enterprise.event.Event;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

public record AlteracaoSaldoEvent(
    Long contaId,
    BigDecimal valorAnterior,
    BigDecimal valorNovo,
    String usuario
) {}
```

```java
@ApplicationScoped
public class ContaService {

    @Inject
    @Auditoria
    Event<AlteracaoSaldoEvent> eventoAuditoria;

    @Transactional
    public void transferir(Long contaOrigem, Long contaDestino, BigDecimal valor) {
        Conta origem = Conta.findById(contaOrigem);
        Conta destino = Conta.findById(contaDestino);

        BigDecimal saldoAnteriorOrigem = origem.saldo;
        BigDecimal saldoAnteriorDestino = destino.saldo;

        origem.saldo = origem.saldo.subtract(valor);
        destino.saldo = destino.saldo.add(valor);

        origem.persist();
        destino.persist();

        // Evento só será entregue se a transação for commitada
        eventoAuditoria.fire(new AlteracaoSaldoEvent(contaOrigem, saldoAnteriorOrigem, origem.saldo, "sistema"));
        eventoAuditoria.fire(new AlteracaoSaldoEvent(contaDestino, saldoAnteriorDestino, destino.saldo, "sistema"));
    }
}
```

```java
@ApplicationScoped
public class AuditoriaObserver {

    @Inject
    AuditoriaRepository auditoriaRepo;

    // Só registra auditoria se a transação foi commitada com sucesso
    public void registrarAuditoria(
            @Observes(during = TransactionPhase.AFTER_SUCCESS) @Auditoria AlteracaoSaldoEvent evento) {
        auditoriaRepo.registrar(
            evento.contaId(),
            evento.valorAnterior(),
            evento.valorNovo(),
            evento.usuario()
        );
    }

    // Se a transação falhou, registra a tentativa de alteração
    public void registrarFalha(
            @Observes(during = TransactionPhase.AFTER_FAILURE) @Auditoria AlteracaoSaldoEvent evento) {
        auditoriaRepo.registrarFalha(
            evento.contaId(),
            evento.valorAnterior(),
            evento.usuario()
        );
    }
}
```

## Startup e Shutdown Events

Eventos de lifecycle da aplicação. Úteis para inicialização e cleanup de recursos.

### @Observes StartupEvent

Executado quando a aplicação **inicia**, após o container CDI estar pronto.

```java
package com.example.lifecycle;

import com.example.config.AppConfig;
import io.quarkus.runtime.StartupEvent;
import org.jboss.logging.Logger;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;

@ApplicationScoped
public class AppStartupListener {

    private static final Logger LOG = Logger.getLogger(AppStartupListener.class);

    @Inject
    AppConfig config;

    // Executado uma vez, no startup da aplicação
    public void onStart(@Observes StartupEvent event) {
        LOG.info("===========================================");
        LOG.info("Aplicação iniciando...");
        LOG.info("Perfil ativo: " + io.quarkus.runtime.configuration.ProfileManager.getActiveProfile());
        LOG.info("===========================================");

        // Inicializa caches
        inicializarCaches();

        // Carrega dados iniciais
        carregarDadosIniciais();

        // Verifica dependências externas
        verificarDependencias();
    }

    private void inicializarCaches() {
        LOG.info("Inicializando caches...");
        // Pre-popula caches
    }

    private void carregarDadosIniciais() {
        LOG.info("Carregando dados iniciais...");
        // Carrega configurações, permissões, etc.
    }

    private void verificarDependencias() {
        LOG.info("Verificando dependências...");
        // Health check de serviços dependentes
    }
}
```

### @Observes ShutdownEvent

Executado quando a aplicação **está sendo desligada** (SIGTERM, Ctrl+C, etc.).

```java
package com.example.lifecycle;

import io.quarkus.runtime.ShutdownEvent;
import org.jboss.logging.Logger;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
public class AppShutdownListener {

    private static final Logger LOG = Logger.getLogger(AppShutdownListener.class);

    // Executado uma vez, no shutdown da aplicação
    public void onStop(@Observes ShutdownEvent event) {
        LOG.info("===========================================");
        LOG.info("Aplicação encerrando...");
        LOG.info("===========================================");

        // Salva estado persistente
        salvarEstado();

        // Fecha conexões pendentes
        fecharConexoes();

        // Envia métricas finais
        enviarMetricasFinais();
    }

    private void salvarEstado() {
        LOG.info("Salvando estado da aplicação...");
    }

    private void fecharConexoes() {
        LOG.info("Fechando conexões pendentes...");
    }

    private void enviarMetricasFinais() {
        LOG.info("Enviando métricas finais...");
    }
}
```

### Startup Sequencial com @Priority

Quando há múltiplos listeners de startup, controle a ordem com `@Priority`.

```java
package com.example.lifecycle;

import io.quarkus.runtime.StartupEvent;
import jakarta.annotation.Priority;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import org.jboss.logging.Logger;

@ApplicationScoped
public class DatabaseStartupListener {

    private static final Logger LOG = Logger.getLogger(DatabaseStartupListener.class);

    @Priority(1) // Executa primeiro (menor número = maior prioridade)
    public void onStart(@Observes StartupEvent event) {
        LOG.info("[1/3] Verificando conexão com banco de dados...");
        verificarConexaoBanco();
    }

    private void verificarConexaoBanco() {
        // Flyway migrations, health check, etc.
    }
}
```

```java
@ApplicationScoped
public class CacheStartupListener {

    private static final Logger LOG = Logger.getLogger(CacheStartupListener.class);

    @Priority(2) // Executa segundo
    public void onStart(@Observes StartupEvent event) {
        LOG.info("[2/3] Inicializando Redis cache...");
        inicializarRedis();
    }

    private void inicializarRedis() {
        // Conecta Redis, pre-popula caches
    }
}
```

```java
@ApplicationScoped
public class SchedulerStartupListener {

    private static final Logger LOG = Logger.getLogger(SchedulerStartupListener.class);

    @Priority(3) // Executa terceiro
    public void onStart(@Observes StartupEvent event) {
        LOG.info("[3/3] Iniciando schedulers...");
        iniciarSchedulers();
    }

    private void iniciarSchedulers() {
        // Inicia jobs agendados
    }
}
```

**Ordem de execução:**
```
StartupEvent com @Priority(1) → @Priority(2) → @Priority(3)
ShutdownEvent com @Priority(3) → @Priority(2) → @Priority(1) (ordem inversa)
```

## Padrões Avançados

### Event com Payload Genérico

```java
package com.example.event;

// Evento genérico com tipo
public record DomainEvent<T>(
    String tipo,
    T payload,
    java.time.Instant timestamp,
    String source
) {
    public static <T> DomainEvent<T> of(String tipo, T payload) {
        return new DomainEvent<>(tipo, payload, java.time.Instant.now(), payload.getClass().getSimpleName());
    }
}
```

```java
@ApplicationScoped
public class DomainEventEmitter {

    @Inject
    Event<DomainEvent<?>> domainEvent;

    public <T> void emit(String tipo, T payload) {
        domainEvent.fire(DomainEvent.of(tipo, payload));
    }
}
```

```java
@ApplicationScoped
public class DomainEventHandler {

    private static final Logger LOG = Logger.getLogger(DomainEventHandler.class);

    public void handleAnyEvent(@Observes DomainEvent<?> event) {
        LOG.infof("[DOMAIN EVENT] tipo=%s, source=%s, payload=%s",
            event.tipo(), event.source(), event.payload());
    }
}
```

### Observer com Condição

```java
@ApplicationScoped
public class ConditionalObserver {

    @ConfigProperty(name = "app.feature.notifications.enabled", defaultValue = "true")
    boolean notificationsEnabled;

    public void onUsuarioCriado(@Observes UsuarioCriadoEvent evento) {
        if (!notificationsEnabled) {
            return; // Skip se feature desabilitada
        }
        enviarNotificacao(evento);
    }
}
```

### Contador de Events

```java
@ApplicationScoped
public class EventCounterObserver {

    private final AtomicInteger usuarioCriadoCount = new AtomicInteger(0);

    public void countUsuarioCriado(@Observes UsuarioCriadoEvent evento) {
        int count = usuarioCriadoCount.incrementAndGet();
        LOG.infof("Total de usuários criados: %d", count);
    }

    public int getTotal() {
        return usuarioCriadoCount.get();
    }
}
```

### Veto de Eventos com Exception

```java
@ApplicationScoped
public class ValidationObserver {

    public void validateUsuarioCriado(@Observes UsuarioCriadoEvent evento) {
        if (evento.email() == null || evento.email().isBlank()) {
            throw new IllegalArgumentException("Email é obrigatório");
        }
        if (evento.nome() == null || evento.nome().isBlank()) {
            throw new IllegalArgumentException("Nome é obrigatório");
        }
    }
}
```

Se este observer (síncrono) lançar exceção, a propagação **interrompe** a execução dos observers subsequentes e a exceção é propagada ao emissor.

## Boas Práticas

### 1. Use Eventos para Comunicação entre Módulos

```java
// ✅ BOA PRÁTICA - Módulos independentes
// modulo-pedido não conhece modulo-estoque, modulo-notificacao, modulo-analytics
public class PedidoService {
    @Inject Event<PedidoCriadoEvent> pedidoCriado;

    public void criarPedido(...) {
        // lógica de pedido
        pedidoCriado.fire(new PedidoCriadoEvent(...));
    }
}

// ✅ Cada módulo reage ao evento
public class EstoqueObserver {
    public void onPedido(@Observes PedidoCriadoEvent e) { /* reserva estoque */ }
}

public class NotificacaoObserver {
    public void onPedido(@Observes PedidoCriadoEvent e) { /* envia notificação */ }
}

// ❌ EVITAR - Acoplamento direto
public class PedidoService {
    @Inject EstoqueService estoque;
    @Inject NotificacaoService notificacao;
    @Inject AnalyticsService analytics;

    public void criarPedido(...) {
        estoque.reservar(...);       // Acoplamento direto
        notificacao.enviar(...);     // Acoplamento direto
        analytics.registrar(...);    // Acoplamento direto
    }
}
```

### 2. Eventos Síncronos para Validação, Assíncronos para Notificação

```java
// ✅ Síncrono para validação (precisa falhar se inválido)
public void validarPedido(@Observes PedidoCriadoEvent evento) {
    if (evento.itens().isEmpty()) {
        throw new IllegalStateException("Pedido sem itens");
    }
}

// ✅ Assíncrono para notificação (não precisa bloquear)
public void enviarNotificacao(@ObservesAsync PedidoCriadoEvent evento) {
    emailService.enviar(evento.clienteEmail(), "Pedido criado!");
}
```

### 3. Eventos Transacionais para Consistência

```java
// ✅ AFTER_SUCCESS garante que o email só será enviado se o pedido foi salvo
public void onPedido(
        @Observes(during = TransactionPhase.AFTER_SUCCESS) PedidoCriadoEvent evento) {
    emailService.enviarConfirmacao(evento);
}

// ❌ Sem fase transacional - email pode ser enviado mesmo se transação falhar
public void onPedido(@Observes PedidoCriadoEvent evento) {
    emailService.enviarConfirmacao(evento); // Pode enviar mesmo com rollback
}
```

### 4. Use Qualificadores para Clareza

```java
// ✅ Qualificador deixa claro o propósito do evento
@Inject @Audit Event<AuditEvent> audit;
@Inject @Notificacao Event<NotificacaoEvent> notificacao;

// ❌ Sem qualificador - difícil saber o que cada evento faz
@Inject Event<Object> eventos;
```

### 5. Eventos Devem Ser Imutáveis

```java
// ✅ Record (imutável por padrão em Java 17+)
public record UsuarioCriadoEvent(Long id, String nome, String email) {}

// ✅ Classe imutável
public final class PedidoFinalizadoEvent {
    private final Long pedidoId;
    private final BigDecimal total;

    public PedidoFinalizadoEvent(Long pedidoId, BigDecimal total) {
        this.pedidoId = pedidoId;
        this.total = total;
    }

    public Long pedidoId() { return pedidoId; }
    public BigDecimal total() { return total; }
}

// ❌ EVITAR - Evento mutável
public class UsuarioEvent {
    public Long id;     // Mutável - perigoso
    public String nome; // Pode ser modificado por observers
}
```

## Troubleshooting

### Observer Não Está Sendo Executado

**Causas comuns:**
1. Bean não tem anotação de scope (`@ApplicationScoped`, etc.)
2. Qualificador não corresponde entre emitter e observer
3. Bean não está sendo indexado pelo ArC

```java
// ✅ Verifique o scope
@ApplicationScoped // Ou @Singleton, @RequestScoped
public class MeuObserver {
    public void onEvento(@Observes MeuEvento evento) { }
}
```

### Erro de Transação Fora de Contexto

```
jakarta.enterprise.context.ContextNotActiveException:
  TransactionScoped context not active
```

**Solução:** Certifique-se de que o método está anotado com `@Transactional` e a extensão Narayana JTA está presente.

### Ordem de Observers Imprevisível

**Solução:** Use `@Priority` para definir ordem explícita:

```java
@Priority(100)
public void primeiro(@Observes MeuEvento e) { }

@Priority(200)
public void segundo(@Observes MeuEvento e) { }
```

## 🔗 Relacionado

- [[00 - Quarkus Core MOC]] - Índice do Core
- [[01 - CDI e Injeção de Dependência]] - Base do sistema de eventos
- [[04 - Lifecycle e Startup]] - StartupEvent e ShutdownEvent
- [[02 - Configuration]] - Configuração de beans
- [[01 - SmallRye Reactive Messaging]] - Alternativa assíncrona com streams
