---
aliases:
  - "Mini-Projetos"
---
# Mini-Projetos

> [[Projetos e Prática MOC]] | [[Exercícios Avançados]]

## 📖 Projetos para Praticar

Projetos completos para aplicar todos os conceitos.

## 🟢 Nível 1: Básico

### 1. Calculadora de Linha de Comando

```
Conceitos: Variáveis, métodos, switch, Scanner
Funcionalidades:
- Operações básicas (+, -, *, /)
- Histórico de operações
- Memória (M+, M-, MR, MC)
```

### 2. Gerenciador de Tarefas (CLI)

```
Conceitos: OOP, Collections, File I/O
Funcionalidades:
- Adicionar/remover tarefas
- Marcar como concluída
- Listar por status
- Salvar/carregar de arquivo JSON
```

### 3. Jogo de Adivinhação

```
Conceitos: Random, loops, condicionais
Funcionalidades:
- Gerar número aleatório
- Dicas (maior/menor)
- Contador de tentativas
- Ranking de melhores
```

## 🟡 Nível 2: Intermediário

### 4. Sistema de Biblioteca

```
Conceitos: OOP, Collections, Exceptions
Funcionalidades:
- CRUD de livros
- Empréstimo/devolução
- Busca por título/autor
- Multas por atraso
- Relatórios
```

### 5. Chat Server (Socket)

```
Conceitos: Threads, Socket I/O, Collections
Funcionalidades:
- Múltiplos clientes
- Mensagens broadcast
- Salas de chat
- Histórico de mensagens
- Usuários online
```

### 6. API REST Simples (HttpServer)

```
Conceitos: HttpServer, JSON, OOP
Funcionalidades:
- Rotas GET/POST/PUT/DELETE
- Parsing de JSON manual
- CRUD de recursos
- Validação de input
- Logging de requests
```

### 7. Analisador de Log

```
Conceitos: Stream API, Regex, File I/O
Funcionalidades:
- Parse de arquivos de log
- Filtrar por nível (ERROR, WARN, INFO)
- Contagem por tipo
- Timeline de erros
- Exportar relatório
```

## 🔴 Nível 3: Avançado

### 8. Sistema de E-commerce

```
Conceitos: SOLID, Patterns, Concorrência
Funcionalidades:
- Catálogo de produtos
- Carrinho de compras
- Checkout com múltiplos métodos de pagamento
- Sistema de usuários e permissões
- Histórico de pedidos
- Cupons de desconto (Strategy)
- Notificações (Observer)
- Cache de produtos
```

### 9. Task Scheduler

```
Conceitos: Concorrência, Date/Time, Patterns
Funcionalidades:
- Agendar tarefas
- Execução em horário específico
- Recorrência (daily, weekly, monthly)
- Retry em caso de falha
- Thread pool management
- Monitoramento de status
```

### 10. Mini Database Engine

```
Conceitos: File I/O, Collections, Parser
Funcionalidades:
- Comandos SQL básicos (SELECT, INSERT, UPDATE, DELETE)
- Parser de SQL
- Storage engine (arquivo)
- Índices
- Transações básicas (ACID simples)
```

### 11. HTTP Client Library

```
Conceitos: Socket, Builder Pattern, Generics
Funcionalidades:
- GET/POST/PUT/DELETE
- Headers customizados
- Query parameters
- Timeout
- Retry automático
- Interceptadores
- Response parsing (JSON → Object)
```

### 12. Event Bus

```
Conceitos: Generics, Concorrência, Observer
Funcionalidades:
- Publish/Subscribe
- Event types genéricos
- Handlers síncronos e assíncronos
- Dead letter queue
- Priority de eventos
- Metrics
```

## 🏗️ Estrutura de Projeto Recomendada

```
projeto/
├─ src/
│  ├─ main/
│  │  ├─ java/
│  │  │  └─ com/seuprojeto/
│  │  │     ├─ model/
│  │  │     ├─ service/
│  │  │     ├─ repository/
│  │  │     ├─ controller/
│  │  │     └─ Main.java
│  │  └─ resources/
│  └─ test/
│     └─ java/
│        └─ com/seuprojeto/
├─ pom.xml (ou build.gradle)
└─ README.md
```

## 🎯 Checklist de Qualidade

- [ ] Testes unitários (JUnit 5)
- [ ] Cobertura de testes (> 80%)
- [ ] Sem warnings do compilador
- [ ] Nomes descritivos
- [ ] Classes pequenas (< 200 linhas)
- [ ] Métodos pequenos (< 20 linhas)
- [ ] Sem código duplicado
- [ ] JavaDoc em APIs públicas
- [ ] README com instruções
- [ ] Build funciona (`mvn clean test`)

## 🔗 Relacionado

- [[Exercícios Básicos]]
- [[Desafios]]
- [[Boas Práticas e Padrões MOC]]
