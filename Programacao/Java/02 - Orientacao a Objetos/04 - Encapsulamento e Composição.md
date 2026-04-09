---
aliases:
  - "Encapsulamento e Composição"
---
# Encapsulamento e Composição

> [[Classes e Objetos]] | [[Interfaces e Classes Abstratas]]

## 📖 Encapsulamento

Encapsulamento é o princípio de **esconder** os detalhes internos de uma classe e expor apenas o necessário.

### Por que Encapsular?

- Proteger dados inválidos
- Flexibilidade para mudar implementação interna
- Controle de acesso
- Invariante de classe garantidos

### Implementação

```java
public class ContaBancaria {
    // Campos privados (escondidos)
    private String titular;
    private double saldo;
    private String senha;
    
    // Construtor
    public ContaBancaria(String titular, double saldoInicial) {
        this.titular = titular;
        setSaldo(saldoInicial);  // Usa setter para validação
    }
    
    // Getter (acesso controlado)
    public String getTitular() {
        return titular;
    }
    
    public double getSaldo() {
        return saldo;
    }
    
    // Setter com validação
    public void setSaldo(double saldo) {
        if (saldo < 0) {
            throw new IllegalArgumentException("Saldo não pode ser negativo");
        }
        this.saldo = saldo;
    }
    
    // Método de negócio
    public void depositar(double valor) {
        if (valor <= 0) {
            throw new IllegalArgumentException("Valor deve ser positivo");
        }
        saldo += valor;
    }
    
    public boolean sacar(double valor) {
        if (valor > saldo) {
            return false;
        }
        saldo -= valor;
        return true;
    }
    
    // Sem setter para senha (não deve ser exposta)
    public void alterarSenha(String antiga, String nova) {
        if (!this.senha.equals(antiga)) {
            throw new SecurityException("Senha incorreta");
        }
        this.senha = nova;
    }
}
```

## 🔓 Níveis de Acesso

```java
public class Exemplo {
    public String publico;       // Todo mundo acessa
    String padrao;               // Só o pacote
    protected String protegido;  // Pacote + subclasses
    private String privado;      // Só esta classe
}
```

### Getters e Setters

```java
public class Pessoa {
    private String nome;
    private int idade;
    private LocalDate nascimento;
    
    // Getter simples
    public String getNome() {
        return nome;
    }
    
    // Setter com validação
    public void setIdade(int idade) {
        if (idade < 0 || idade > 150) {
            throw new IllegalArgumentException("Idade inválida");
        }
        this.idade = idade;
    }
    
    // Getter defensivo (cópias)
    public LocalDate getNascimento() {
        return nascimento;  // LocalDate é imutável, seguro
    }
    
    // Para objetos mutáveis, retorne cópia
    private List<String> segredos = new ArrayList<>();
    
    public List<String> getSegredos() {
        return new ArrayList<>(segredos);  // Cópia defensiva
    }
    
    // Getter computado
    public int anoNascimento() {
        return nascimento.getYear();
    }
    
    // Boolean getter (is)
    private boolean ativo;
    
    public boolean isAtivo() {
        return ativo;
    }
}
```

## 📦 Composição

Composição é o princípio de criar objetos complexos **combinando** objetos mais simples.

### Composição vs Herança

```java
// ❌ Herança forçada (Carro NÃO É Motor)
public class Carro extends Motor { }

// ✅ Composição (Carro TEM Motor)
public class Carro {
    private Motor motor;
    private Roda[] rodas;
    private Porta[] portas;
    
    public Carro() {
        this.motor = new Motor();
        this.rodas = new Roda[4];
        this.portas = new Porta[4];
    }
    
    public void ligar() {
        motor.ligar();  // Delega ao componente
    }
}
```

### Exemplo Prático

```java
// Componentes
public class Endereco {
    private String rua;
    private String cidade;
    private String estado;
    
    public Endereco(String rua, String cidade, String estado) {
        this.rua = rua;
        this.cidade = cidade;
        this.estado = estado;
    }
    
    @Override
    public String toString() {
        return "%s, %s - %s".formatted(rua, cidade, estado);
    }
}

public class Telefone {
    private String ddd;
    private String numero;
    
    public Telefone(String ddd, String numero) {
        this.ddd = ddd;
        this.numero = numero;
    }
}

// Classe composta
public class Cliente {
    private String nome;
    private Endereco endereco;  // Composição
    private List<Telefone> telefones;  // Composição
    
    public Cliente(String nome, Endereco endereco) {
        this.nome = nome;
        this.endereco = endereco;
        this.telefones = new ArrayList<>();
    }
    
    public void adicionarTelefone(Telefone tel) {
        telefones.add(tel);
    }
    
    public String getEnderecoCompleto() {
        return endereco.toString();  // Delega
    }
    
    public List<String> getTelefonesFormatados() {
        return telefones.stream()
            .map(t -> "(%s) %s".formatted(t.ddd(), t.numero()))
            .toList();
    }
}

// Uso
Endereco end = new Endereco("Rua A", "São Paulo", "SP");
Cliente cliente = new Cliente("João", end);
cliente.adicionarTelefone(new Telefone("11", "99999-9999"));
```

## 🔗 Builder Pattern (para objetos complexos)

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
            if (nome == null || nome.isEmpty()) {
                throw new IllegalStateException("Nome obrigatório");
            }
            return new Usuario(this);
        }
    }
}

// Uso fluente
Usuario user = new Usuario.Builder("João", "joao@email.com")
    .idade(25)
    .telefone("11-99999-9999")
    .build();
```

## 📊 Objetos Imutáveis

```java
public final class Dinheiro {  // final: não pode estender
    private final BigDecimal valor;  // final: não muda
    private final String moeda;
    
    public Dinheiro(BigDecimal valor, String moeda) {
        this.valor = valor;
        this.moeda = moeda;
    }
    
    // Sem setters!
    
    public BigDecimal valor() {
        return valor;  // BigDecimal é imutável
    }
    
    public String moeda() {
        return moeda;
    }
    
    // Métodos que retornam novos objetos
    public Dinheiro somar(Dinheiro outro) {
        if (!moeda.equals(outro.moeda)) {
            throw new IllegalArgumentException("Moedas diferentes");
        }
        return new Dinheiro(valor.add(outro.valor), moeda);
    }
}
```

### Vantagens da Imutabilidade

- Thread-safe por natureza
- Fácil de testar
- hashCode/hashCode estáveis
- Sem efeitos colaterais

## 🎯 Boas Práticas

- Sempre encapsule campos (`private`)
- Valide dados nos setters/construtores
- Retorne cópias defensivas para objetos mutáveis
- Prefira **composição** sobre herança
- Use Builder para muitos parâmetros
- Considere imutabilidade quando possível
- Exponha comportamento, não dados
- Use records para dados imutáveis simples

## 🔗 Relacionado

- [[Classes e Objetos]]
- [[Interfaces e Classes Abstratas]]
- [[Boas Práticas e Padrões]]
