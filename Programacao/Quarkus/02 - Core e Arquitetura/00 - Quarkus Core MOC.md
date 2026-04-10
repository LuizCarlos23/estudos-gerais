# Quarkus Core e Arquitetura

> 💻 [[00 - Quarkus MOC]] | [[05 - Java Avancado]]

Fundamentos do core do Quarkus: injeção de dependência com ArC, configuração type-safe, sistema de eventos e gerenciamento de lifecycle.

## 🗺️ Mapa de Aprendizado

```
CDI → Configuration → Events → Lifecycle
```

## 📚 Módulos

### [[01 - CDI e Injeção de Dependência]]
- Container ArC (build-time CDI)
- Scopes: @ApplicationScoped, @RequestScoped, @Singleton
- @Inject, @Produces, @Named
- @Alternative e @Default
- Injeção por construtor (boa prática)
- Diferenças entre CDI (Quarkus) e Spring (@Service/@Component)

### [[02 - Configuration]]
- @ConfigProperty e @ConfigMapping
- application.properties com perfis (%dev, %test, %prod)
- ConfigSource ordering e precedência
- Variáveis de ambiente overriding
- Validação de configuração
- Config dinâmico com ConfigProvider

### [[03 - Events e Observers]]
- @Observes e @ObservesAsync
- Qualificadores de eventos
- Eventos transacionais (@Observes durante TransactionPhase)
- Startup e Shutdown events
- Padrão observer em aplicações Quarkus

### [[04 - Lifecycle e Startup]]
- @PostConstruct e @PreDestroy
- StartupEvent e ShutdownEvent
- Service bindings
- @Recorder para inicialização em build-time
- Ordem de inicialização

## 🔗 Relacionado

- [[00 - Quarkus MOC]] - Mapa principal do Quarkus
- [[01 - O que é Quarkus]] - Introdução ao framework
- [[04 - Extensions]] - Sistema de extensões
- [[01 - RESTEasy Reactive]] - REST com Quarkus

## 📝 Notas

- O container ArC é uma implementação CDI otimizada para build-time
- Quarkus 3.x usa CDI 4.0 (Jakarta EE 10)
- A maioria dos beans são resolvidos em build-time, não em runtime
- Configuration é resolvida durante o build, com fallback para runtime
- Events são a forma recomendada de comunicação loose coupling entre componentes
