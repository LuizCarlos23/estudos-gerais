# SOLID Principles

> [[00 - Boas Práticas e Padrões MOC]] | [[03 - Design Patterns]]

## 📖 O que é SOLID?

5 princípios para design de software mais flexível e manutenível.

## 1️⃣ S - Single Responsibility Principle (SRP)

Uma classe deve ter **uma, e apenas uma**, razão para mudar.

```java
// ❌ Viola SRP
public class Usuario {
    public void salvarNoBanco() { }
    public void gerarRelatorio() { }
    public void enviarEmail() { }
}

// ✅ Aplica SRP
public class Usuario {
    // Dados e lógica de domínio
}

public class UsuarioRepository {
    public void salvar(Usuario usuario) { }
}

public class UsuarioEmailService {
    public void enviarBoasVindas(Usuario usuario) { }
}

public class RelatorioGerador {
    public Relatorio gerar(List<Usuario> usuarios) { }
}
```

## 2️⃣ O - Open/Closed Principle (OCP)

Aberto para **extensão**, fechado para **modificação**.

```java
// ❌ Viola OCP
public double calcularArea(List<Forma> formas) {
    double total = 0;
    for (Forma forma : formas) {
        if (forma instanceof Circulo c) {
            total += Math.PI * c.raio() * c.raio();
        } else if (forma instanceof Retangulo r) {
            total += r.largura() * r.altura();
        }
        // Adicionar nova forma = modificar código
    }
    return total;
}

// ✅ Aplica OCP
public sealed interface Forma {
    double area();
}

public record Circulo(double raio) implements Forma {
    public double area() { return Math.PI * raio * raio; }
}

public record Retangulo(double largura, double altura) implements Forma {
    public double area() { return largura * altura; }
}

// Adicionar nova forma = só criar nova classe
public record Triangulo(double base, double altura) implements Forma {
    public double area() { return (base * altura) / 2; }
}

// Código cliente não muda
double total = formas.stream().mapToDouble(Forma::area).sum();
```

## 3️⃣ L - Liskov Substitution Principle (LSP)

Subclasses devem ser **substituíveis** por suas classes base.

```java
// ❌ Viola LSP
public class Passaro {
    public void voar() { }
}

public class Pinguim extends Passaro {
    @Override
    public void voar() {
        throw new UnsupportedOperationException("Pinguins não voam");
    }
}

// Código que quebra
void fazerVoar(Passaro passaro) {
    passaro.voar();  // Pinguim lança exceção!
}

// ✅ Aplica LSP
public interface Passaro { }

public interface PassaroVoador extends Passaro {
    void voar();
}

public class Pardal implements PassaroVoador {
    public void voar() { }
}

public class Pinguim implements Passaro { }

// Agora é type-safe
void fazerVoar(PassaroVoador passaro) {
    passaro.voar();  // Só pássaros que voam
}
```

## 4️⃣ I - Interface Segregation Principle (ISP)

Muitas interfaces específicas são melhores que uma **interface geral**.

```java
// ❌ Viola ISP
public interface Trabalhador {
    void trabalhar();
    void comer();
    void dormir();
}

public class Robo implements Trabalhador {
    public void trabalhar() { }
    public void comer() { 
        throw new UnsupportedOperationException();  // Robô não come
    }
    public void dormir() { 
        throw new UnsupportedOperationException();  // Robô não dorme
    }
}

// ✅ Aplica ISP
public interface Trabalhador {
    void trabalhar();
}

public interface SerVivo {
    void comer();
    void dormir();
}

public class Robo implements Trabalhador {
    public void trabalhar() { }
}

public class Humano implements Trabalhador, SerVivo {
    public void trabalhar() { }
    public void comer() { }
    public void dormir() { }
}
```

## 5️⃣ D - Dependency Inversion Principle (DIP)

Dependa de **abstrações**, não de concreções.

```java
// ❌ Viola DIP
public class PedidoService {
    private MySQLRepository repository = new MySQLRepository();
    
    public void processar(Pedido pedido) {
        repository.salvar(pedido);  // Acoplado a MySQL
    }
}

// ✅ Aplica DIP
public interface Repository {
    void salvar(Pedido pedido);
    Optional<Pedido> buscar(Long id);
}

public class MySQLRepository implements Repository {
    public void salvar(Pedido pedido) { }
    public Optional<Pedido> buscar(Long id) { return Optional.empty(); }
}

public class PedidoService {
    private final Repository repository;  // Depende de abstraction
    
    // Injeção por construtor
    public PedidoService(Repository repository) {
        this.repository = repository;
    }
    
    public void processar(Pedido pedido) {
        repository.salvar(pedido);
    }
}

// Configuração (composition root)
Repository repo = new MySQLRepository();
PedidoService service = new PedidoService(repo);
```

## 🎯 Aplicação Completa

```java
// SRP: Separar responsabilidades
public record Pedido(Long id, List<Item> itens, Status status) { }

public interface Repository<T> {
    void salvar(T entity);
    Optional<T> buscar(Long id);
}

public interface Notificador {
    void notificar(Usuario usuario, String mensagem);
}

// OCP: Extensível
public sealed interface Status { }
public record Pendente() implements Status { }
public record Aprovado() implements Status { }
public record Cancelado() implements Status { }

// DIP: Injeção de dependência
public class PedidoService {
    private final Repository<Pedido> repository;
    private final Notificador notificador;
    
    public PedidoService(Repository<Pedido> repository, 
                        Notificador notificador) {
        this.repository = repository;
        this.notificador = notificador;
    }
    
    public void aprovar(Long pedidoId) {
        Pedido pedido = repository.buscar(pedidoId)
            .orElseThrow(() -> new NotFoundException("Pedido não encontrado"));
        
        // Processar aprovação
        repository.salvar(pedido);
        notificador.notificar(pedido.usuario(), "Pedido aprovado!");
    }
}
```

## 🎯 Boas Práticas

- SRP: Uma classe, uma razão para mudar
- OCP: Use interfaces e polimorfismo
- LSP: Subclasses devem substituir pais sem quebrar
- ISP: Interfaces pequenas e focadas
- DIP: Injete dependências, não crie internas
- Prefira composição a herança
- Programe para interfaces

## 🔗 Relacionado

- [[03 - Design Patterns]]
- [[02 - Clean Code]]
- <!-- [[Refatoração]] - arquivo a criar -->
