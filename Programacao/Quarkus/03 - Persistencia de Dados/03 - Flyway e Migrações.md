# Flyway e Migrações

> [[01 - Hibernate ORM com Panache]] | [[00 - Persistencia MOC]]

## 📖 O que é Flyway?

Versionamento de **banco de dados** via SQL migrations.

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-flyway</artifactId>
</dependency>
```

```properties
quarkus.flyway.migrate-at-start=true
quarkus.flyway.baseline-on-migrate=true
quarkus.flyway.locations=filesystem:src/main/resources/db/migration
```

## 📁 Estrutura

```
src/main/resources/
└─ db/
   └─ migration/
      ├─ V1.0.0__initial_schema.sql
      ├─ V1.1.0__add_usuarios_table.sql
      ├─ V1.2.0__add_pedidos_table.sql
      ├─ V2.0.0__refactor_users.sql
      └─ R__update_views.sql  (repeatable)
```

## 📝 Migrations

```sql
-- V1.0.0__initial_schema.sql
CREATE TABLE usuario (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    idade INTEGER,
    ativo BOOLEAN DEFAULT true,
    criado_em TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_usuario_email ON usuario(email);
CREATE INDEX idx_usuario_ativo ON usuario(ativo);

-- V1.1.0__add_pedidos_table.sql
CREATE TABLE pedido (
    id BIGSERIAL PRIMARY KEY,
    usuario_id BIGINT REFERENCES usuario(id),
    total DECIMAL(10,2) NOT NULL,
    status VARCHAR(50) DEFAULT 'PENDENTE',
    criado_em TIMESTAMP DEFAULT NOW()
);

CREATE TABLE item_pedido (
    id BIGSERIAL PRIMARY KEY,
    pedido_id BIGINT REFERENCES pedido(id),
    produto VARCHAR(255) NOT NULL,
    quantidade INTEGER NOT NULL,
    preco DECIMAL(10,2) NOT NULL
);

-- V1.2.0__add_indexes.sql
CREATE INDEX idx_pedido_usuario ON pedido(usuario_id);
CREATE INDEX idx_pedido_status ON pedido(status);
CREATE INDEX idx_item_pedido_pedido ON item_pedido(pedido_id);

-- R__update_views.sql (repeatable - roda sempre que muda)
CREATE OR REPLACE VIEW v_resumo_pedido AS
SELECT 
    p.id,
    u.nome as usuario_nome,
    p.total,
    p.status,
    p.criado_em,
    COUNT(ip.id) as total_itens
FROM pedido p
JOIN usuario u ON p.usuario_id = u.id
LEFT JOIN item_pedido ip ON ip.pedido_id = p.id
GROUP BY p.id, u.nome, p.total, p.status, p.criado_em;
```

## 🔧 Comandos

```bash
# Migrar na inicialização (config padrão)
quarkus.flyway.migrate-at-start=true

# Clean + Migrate (dev)
quarkus.flyway.clean-at-start=true

# Info sobre migrations
quarkus flyway info

# Migrar manualmente
quarkus flyway migrate

# Repair (fix metadata após falha)
quarkus flyway repair
```

## 🔄 Dev Services

```properties
# Dev Services sobe PostgreSQL + roda Flyway automaticamente
# Sem configurar nada:

quarkus datasource db-kind=postgresql
quarkus.flyway.migrate-at-start=true

# Ao rodar quarkus dev:
# 1. Sobe container PostgreSQL
# 2. Roda migrations
# 3. App conecta e usa
```

## 📊 Múltiplos Datasources

```properties
# Default
quarkus.datasource.db-kind=postgresql
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/app
quarkus.flyway.migrate-at-start=true

# Analytics (separado)
quarkus.datasource.analytics.db-kind=postgresql
quarkus.datasource.analytics.jdbc.url=jdbc:postgresql://localhost:5432/analytics
quarkus.flyway.analytics.migrate-at-start=true
quarkus.flyway.analytics.locations=filesystem:src/main/resources/db/analytics
```

```sql
-- src/main/resources/db/analytics/V1.0.0__analytics_schema.sql
CREATE TABLE evento_analitico (
    id BIGSERIAL PRIMARY KEY,
    tipo VARCHAR(100),
    dados JSONB,
    criado_em TIMESTAMP DEFAULT NOW()
);
```

## ⚠️ Boas Práticas

- Migrations **imutáveis** (nunca altere migrada)
- Nomenclatura: `V{versão}__{descricao}.sql`
- Use **repeatable** (`R__`) para views/procedures
- Nunca use `clean-at-start=true` em produção
- Teste rollback antes de migrar produção
- Versionar migrations junto com código
- Use `baseline-on-migrate=true` para DBs existentes

## 🔗 Relacionado

- [[01 - Hibernate ORM com Panache]]
- [[00 - Persistencia MOC]]
