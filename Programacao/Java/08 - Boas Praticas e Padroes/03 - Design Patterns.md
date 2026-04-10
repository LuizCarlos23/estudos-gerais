# Design Patterns

> [[00 - Boas Práticas e Padrões MOC]] | [[01 - SOLID Principles]]

## 📖 O que são Design Patterns?

Soluções reutilizáveis para problemas **comuns** de design.

## 🏗️ Criacionais

### Builder

```java
public class Usuario {
    private String nome;
    private String email;
    private int idade;
    private String telefone;
    
    private Usuario(Builder builder) {
        this.nome = builder.nome;
        this.email = builder.email;
        this.idade = builder.idade;
        this.telefone = builder.telefone;
    }
    
    public static class Builder {
        private String nome;
        private String email;
        private int idade;
        private String telefone;
        
        public Builder(String nome, String email) {
            this.nome = nome;
            this.email = email;
        }
        
        public Builder idade(int idade) {
            this.idade = idade;
            return this;
        }
        
        public Builder telefone(String telefone) {
            this.telefone = telefone;
            return this;
        }
        
        public Usuario build() {
            if (nome == null || email == null) {
                throw new IllegalStateException("Campos obrigatórios");
            }
            return new Usuario(this);
        }
    }
}

// Uso
Usuario user = new Usuario.Builder("João", "joao@email.com")
    .idade(25)
    .telefone("11-99999-9999")
    .build();
```

### Factory Method

```java
public interface Notificacao {
    void enviar(String mensagem);
}

public class EmailNotificacao implements Notificacao {
    public void enviar(String mensagem) {
        // Envio por email
    }
}

public class SMSNotificacao implements Notificacao {
    public void enviar(String mensagem) {
        // Envio por SMS
    }
}

public abstract class NotificacaoFactory {
    public abstract Notificacao criarNotificacao();
    
    public void notificar(String mensagem) {
        Notificacao notif = criarNotificacao();
        notif.enviar(mensagem);
    }
}

public class EmailFactory extends NotificacaoFactory {
    public Notificacao criarNotificacao() {
        return new EmailNotificacao();
    }
}

// Uso
NotificacaoFactory factory = new EmailFactory();
factory.notificar("Pedido aprovado!");
```

### Singleton

```java
// Thread-safe com initialization-on-demand holder
public class DatabaseConnection {
    private DatabaseConnection() { }
    
    private static class Holder {
        static final DatabaseConnection INSTANCE = new DatabaseConnection();
    }
    
    public static DatabaseConnection getInstance() {
        return Holder.INSTANCE;
    }
}

// Enum singleton (mais simples)
public enum DatabaseConnection {
    INSTANCE;
    
    public void connect() { }
}
```

## 📐 Estruturais

### Adapter

```java
// API externa incompatível
public interface PagamentoGateway {
    void pagar(BigDecimal valor, String moeda);
}

// Serviço existente
public class StripeService {
    public void charge(double amount, String currency) { }
}

// Adapter
public class StripeAdapter implements PagamentoGateway {
    private final StripeService stripe = new StripeService();
    
    @Override
    public void pagar(BigDecimal valor, String moeda) {
        stripe.charge(valor.doubleValue(), moeda);
    }
}

// Uso
PagamentoGateway gateway = new StripeAdapter();
gateway.pagar(new BigDecimal("99.90"), "BRL");
```

### Decorator

```java
public interface Servico {
    BigDecimal calcularCusto();
}

public class ServicoBasico implements Servico {
    public BigDecimal calcularCusto() {
        return new BigDecimal("100");
    }
}

public class ServicoDecorator implements Servico {
    protected final Servico servico;
    
    public ServicoDecorator(Servico servico) {
        this.servico = servico;
    }
    
    public BigDecimal calcularCusto() {
        return servico.calcularCusto();
    }
}

public class ServicoPremium extends ServicoDecorator {
    public ServicoPremium(Servico servico) {
        super(servico);
    }
    
    @Override
    public BigDecimal calcularCusto() {
        return super.calcularCusto().add(new BigDecimal("50"));
    }
}

public class Suporte24h extends ServicoDecorator {
    public Suporte24h(Servico servico) {
        super(servico);
    }
    
    @Override
    public BigDecimal calcularCusto() {
        return super.calcularCusto().add(new BigDecimal("30"));
    }
}

// Uso
Servico servico = new Suporte24h(
    new ServicoPremium(
        new ServicoBasico()
    )
);
servico.calcularCusto();  // 180
```

### Composite

```java
public interface Componente {
    BigDecimal preco();
}

public class Produto implements Componente {
    private String nome;
    private BigDecimal preco;
    
    public BigDecimal preco() { return preco; }
}

public class Kit implements Componente {
    private String nome;
    private List<Componente> itens = new ArrayList<>();
    
    public void adicionar(Componente componente) {
        itens.add(componente);
    }
    
    public BigDecimal preco() {
        return itens.stream()
            .map(Componente::preco)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}

// Uso
Kit kit = new Kit("Kit Gaming");
kit.adicionar(new Produto("Mouse", new BigDecimal("150")));
kit.adicionar(new Produto("Teclado", new BigDecimal("250")));
kit.adicionar(new Produto("Headset", new BigDecimal("200")));
kit.preco();  // 600
```

## 🔄 Comportamentais

### Strategy

```java
public interface DescontoStrategy {
    BigDecimal aplicarDesconto(BigDecimal valor, Cliente cliente);
}

public class DescontoPadrao implements DescontoStrategy {
    public BigDecimal aplicarDesconto(BigDecimal valor, Cliente cliente) {
        return valor;  // Sem desconto
    }
}

public class DescontoVIP implements DescontoStrategy {
    public BigDecimal aplicarDesconto(BigDecimal valor, Cliente cliente) {
        return valor.multiply(new BigDecimal("0.9"));  // 10% off
    }
}

public class DescontoBlackFriday implements DescontoStrategy {
    public BigDecimal aplicarDesconto(BigDecimal valor, Cliente cliente) {
        return valor.multiply(new BigDecimal("0.75"));  // 25% off
    }
}

public class CalculadorDeDesconto {
    public BigDecimal calcular(BigDecimal valor, Cliente cliente, 
                              DescontoStrategy strategy) {
        return strategy.aplicarDesconto(valor, cliente);
    }
}

// Uso
CalculadorDeDesconto calculador = new CalculadorDeDesconto();
BigDecimal valorFinal = calculador.calcular(
    new BigDecimal("100"), 
    cliente, 
    new DescontoVIP()
);
```

### Observer

```java
public interface Observer {
    void atualizar(Evento evento);
}

public interface Subject {
    void addObserver(Observer observer);
    void removeObserver(Observer observer);
    void notificarObservadores(Evento evento);
}

public class PedidoSubject implements Subject {
    private List<Observer> observers = new CopyOnWriteArrayList<>();
    
    public void addObserver(Observer observer) {
        observers.add(observer);
    }
    
    public void removeObserver(Observer observer) {
        observers.remove(observer);
    }
    
    public void notificarObservadores(Evento evento) {
        observers.forEach(o -> o.atualizar(evento));
    }
}

// Uso
PedidoSubject subject = new PedidoSubject();
subject.addObserver(evento -> emailService.enviar("Pedido " + evento));
subject.addObserver(evento -> smsService.enviar("Novo evento: " + evento));
subject.addObserver(evento -> estoqueService.atualizar(evento));

subject.notificarObservadores("APROVADO");
```

### Template Method

```java
public abstract class Relatorio {
    public final void gerar() {
        cabecalho();
        corpo();
        rodape();
    }
    
    protected abstract void cabecalho();
    protected abstract void corpo();
    protected abstract void rodape();
}

public class RelatorioVendas extends Relatorio {
    protected void cabecalho() {
        System.out.println("=== Relatório de Vendas ===");
    }
    
    protected void corpo() {
        System.out.println("Dados de vendas...");
    }
    
    protected void rodape() {
        System.out.println("=== Fim ===");
    }
}

public class RelatorioEstoque extends Relatorio {
    protected void cabecalho() {
        System.out.println("=== Relatório de Estoque ===");
    }
    
    protected void corpo() {
        System.out.println("Dados de estoque...");
    }
    
    protected void rodape() {
        System.out.println("=== Fim ===");
    }
}
```

## 🎯 Boas Práticas

- Não use patterns por usar (YAGNI)
- Escolha pattern baseado no problema
- Combine patterns quando necessário
- Refatore para patterns gradualmente
- Documente qual pattern está usando
- Prefira composição a herança
- Mantenha simplicidade (KISS)

## 🔗 Relacionado

- [[01 - SOLID Principles]]
- [[02 - Clean Code]]
- <!-- [[Refatoração]] - arquivo a criar -->
