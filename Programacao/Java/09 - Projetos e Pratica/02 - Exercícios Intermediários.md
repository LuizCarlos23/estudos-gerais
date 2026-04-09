---
aliases:
  - "Exercícios Intermediários"
---
# Exercícios Intermediários

> [[Exercícios Básicos]] | [[Projetos e Prática MOC]]

## 📝 Collections e Generics

### Exercício 1: Sistema de Votação

```java
// Conte votos e determine vencedor
public class SistemaVotacao {
    public static String votar(List<String> votos) {
        Map<String, Long> contagem = votos.stream()
            .collect(Collectors.groupingBy(v -> v, Collectors.counting()));
        
        return contagem.entrySet().stream()
            .max(Map.Entry.comparingByValue())
            .map(Map.Entry::getKey)
            .orElse("Empate");
    }
}

List<String> votos = List.of("A", "B", "A", "C", "A", "B", "A");
SistemaVotacao.votar(votos);  // "A"
```

### Exercício 2: Agrupamento de Anagramas

```java
// Agrupe palavras que são anagramas
public List<List<String>> agruparAnagramas(List<String> palavras) {
    return palavras.stream()
        .collect(Collectors.groupingBy(
            p -> p.chars().sorted().collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append).toString()
        ))
        .values()
        .stream()
        .toList();
}

agruparAnagramas(List.of("amo", "roma", "oma", "maro", "mora"));
// [[amo, oma], [roma, maro, mora]]
```

## 📝 Stream API

### Exercício 3: Pipeline de Dados

```java
record Funcionario(String nome, String departamento, double salario, int anos) { }

List<Funcionario> funcionarios = ...;

// 1. Média salarial por departamento
Map<String, Double> mediaPorDepto = funcionarios.stream()
    .collect(Collectors.groupingBy(
        Funcionario::departamento,
        Collectors.averagingDouble(Funcionario::salario)
    ));

// 2. Funcionário com maior salário por departamento
Map<String, Optional<Funcionario>> maisBemPago = funcionarios.stream()
    .collect(Collectors.groupingBy(
        Funcionario::departamento,
        Collectors.maxBy(Comparator.comparingDouble(Funcionario::salario))
    ));

// 3. Total de salários por departamento
Map<String, Double> totalPorDepto = funcionarios.stream()
    .collect(Collectors.groupingBy(
        Funcionario::departamento,
        Collectors.summingDouble(Funcionario::salario)
    ));

// 4. Funcionários com salário acima da média
double mediaGeral = funcionarios.stream()
    .mapToDouble(Funcionario::salario)
    .average().orElse(0);

List<Funcionario> acimaDaMedia = funcionarios.stream()
    .filter(f -> f.salario() > mediaGeral)
    .toList();

// 5. Ranking por tempo de empresa
List<Funcionario> ranking = funcionarios.stream()
    .sorted(Comparator.comparingInt(Funcionario::anos).reversed())
    .limit(10)
    .toList();
```

## 📝 OOP Avançado

### Exercício 4: Sistema de Pagamento

```java
public sealed interface Pagamento {
    BigDecimal valor();
    String processar();
}

public record PagamentoCartao(BigDecimal valor, String numeroCartao) implements Pagamento {
    public String processar() {
        return "Cartão: R$ " + valor;
    }
}

public record PagamentoBoleto(BigDecimal valor, String codigoBarras) implements Pagamento {
    public String processar() {
        return "Boleto: R$ " + valor;
    }
}

public record PagamentoPix(BigDecimal valor, String chave) implements Pagamento {
    public String processar() {
        return "Pix: R$ " + valor;
    }
}

public class ProcessadorDePagamento {
    public String processar(Pagamento pagamento) {
        return switch (pagamento) {
            case PagamentoCartao p -> "Processando cartão: " + p.valor();
            case PagamentoBoleto p -> "Gerando boleto: " + p.valor();
            case PagamentoPix p -> "Enviando Pix: " + p.valor();
        };
    }
}
```

### Exercício 5: Sistema de Notificações (Observer)

```java
public interface Observer {
    void atualizar(String evento);
}

public class Notificador {
    private List<Observer> observers = new CopyOnWriteArrayList<>();
    
    public void addObserver(Observer observer) {
        observers.add(observer);
    }
    
    public void removerObserver(Observer observer) {
        observers.remove(observer);
    }
    
    public void notificar(String evento) {
        observers.forEach(o -> o.atualizar(evento));
    }
}

// Uso
Notificador notificador = new Notificador();
notificador.addObserver(evento -> System.out.println("Email: " + evento));
notificador.addObserver(evento -> System.out.println("SMS: " + evento));
notificador.notificar("Pedido aprovado");
```

## 📝 Optional e Exceptions

### Exercício 6: Repository Pattern

```java
public interface Repository<T, ID> {
    Optional<T> findById(ID id);
    List<T> findAll();
    T save(T entity);
    void deleteById(ID id);
}

public class UsuarioRepository implements Repository<Usuario, Long> {
    private Map<Long, Usuario> db = new ConcurrentHashMap<>();
    private AtomicLong idCounter = new AtomicLong(1);
    
    public Optional<Usuario> findById(Long id) {
        return Optional.ofNullable(db.get(id));
    }
    
    public List<Usuario> findAll() {
        return List.copyOf(db.values());
    }
    
    public Usuario save(Usuario usuario) {
        Long id = usuario.id() != null ? usuario.id() : idCounter.getAndIncrement();
        Usuario salvo = usuario.withId(id);
        db.put(id, salvo);
        return salvo;
    }
    
    public void deleteById(Long id) {
        db.remove(id);
    }
}

// Uso com Optional
Usuario usuario = repository.findById(1L)
    .orElseThrow(() -> new NotFoundException("Usuário não encontrado"));

String email = repository.findById(1L)
    .map(Usuario::email)
    .orElse("email@padrao.com");
```

## 📝 Date/Time API

### Exercício 7: Calculadora de Idade

```java
public long calcularIdade(LocalDate nascimento) {
    return ChronoUnit.YEARS.between(nascimento, LocalDate.now());
}

// Próximo aniversário
public long diasParaProximoAniversario(LocalDate nascimento) {
    LocalDate proximo = nascimento.withYear(LocalDate.now().getYear());
    if (proximo.isBefore(LocalDate.now())) {
        proximo = proximo.plusYears(1);
    }
    return ChronoUnit.DAYS.between(LocalDate.now(), proximo);
}

// Dia da semana que nasceu
public DayOfWeek diaDaSemana(LocalDate nascimento) {
    return nascimento.getDayOfWeek();
}

// Uso
LocalDate nascimento = LocalDate.of(1990, 5, 15);
calcularIdade(nascimento);  // 33
diasParaProximoAniversario(nascimento);  // X dias
diaDaSemana(nascimento);  // TUESDAY
```

## 🎯 Desafios

1. Implementar LRU Cache com LinkedHashMap
2. Sistema de estacionamento com fila priority
3. Validador de CPF/CNPJ
4. Conversor de moedas com histórico
5. Gerador de combinatórios (permutações, combinações)
6. Sistema de autenticação com tokens
7. Parser de CSV customizado
8. Jogo da velha com IA simples
9. Simulador de dado com estatísticas
10. Sistema de ranking com ELO

## 🔗 Relacionado

- [[Exercícios Avançados]]
- [[Mini-Projetos]]
- [[Collections e Generics MOC]]
