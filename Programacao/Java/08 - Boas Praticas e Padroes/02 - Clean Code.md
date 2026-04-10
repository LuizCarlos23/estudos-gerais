# Clean Code

> [[00 - Boas Práticas e Padrões MOC]] | [[01 - SOLID Principles]]

## 📖 Princípios de Código Limpo

Código é lido mais vezes do que escrito. Otimize para **legibilidade**.

## 📝 Nomenclatura

### Variáveis

```java
// ❌ Ruim
int d;
int dias;
int ds;

// ✅ Bom
int diasDecorridos;
int elapsedTimeInDays;

// ❌ Ruim
List<Usuario> lista;
String dados;

// ✅ Bom
List<Usuario> usuariosAtivos;
String jsonUsuario;
```

### Métodos

```java
// ❌ Ruim
void processar() { }
void fazerAlgo() { }

// ✅ Bom
void calcularSalarioLiquido() { }
void enviarEmailBoasVindas() { }
boolean isUsuarioElegivel() { }

// Prefixos claros
// is/has/can: boolean
// get: retorna valor
// set: modifica valor
// create: cria e retorna
// find: busca e retorna
```

### Classes

```java
// ❌ Ruim
class Gerenciador { }
class Utils { }
class Dados { }

// ✅ Bom
class ProcessadorDePagamento { }
class ValidadorDeUsuario { }
class RepositorioDeProduto { }

// Convenções
// Classes: substantivo, PascalCase
// Métodos: verbo, camelCase
// Constantes: UPPER_SNAKE_CASE
```

## 📐 Formatação

```java
// Espaçamento vertical: código relacionado junto
public class Pedido {
    private final List<Item> itens;
    private final Usuario usuario;
    
    public Pedido(Usuario usuario) {
        this.usuario = usuario;
        this.itens = new ArrayList<>();
    }
    
    public void adicionarItem(Item item) {
        itens.add(item);
    }
    
    public BigDecimal total() {
        return itens.stream()
            .map(Item::subtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}

// Espaçamento horizontal
// ✅ Bom
if (condicao) {
    resultado = calcular(valor1, valor2);
}

// Operadores com espaço
int soma = a + b;
```

## 🧱 Funções

### Curtas

```java
// ❌ Ruim: função gigante
public void processarPedido(Pedido pedido) {
    // 100 linhas fazendo tudo...
}

// ✅ Bom: decompor
public void processarPedido(Pedido pedido) {
    validarPedido(pedido);
    calcularImpostos(pedido);
    atualizarEstoque(pedido);
    enviarConfirmacao(pedido);
}

private void validarPedido(Pedido pedido) { }
private void calcularImpostos(Pedido pedido) { }
private void atualizarEstoque(Pedido pedido) { }
private void enviarConfirmacao(Pedido pedido) { }
```

### Um Nível de Abstração

```java
// ❌ Mistura níveis
public void processar() {
    validarRegrasDeNegocio();  // Alto nível
    for (Item item : itens) {  // Médio nível
        if (item.getQuantidade() > 0) {  // Baixo nível
            estoque -= item.getQuantidade();  // Baixo nível
        }
    }
    notificarUsuario();  // Alto nível
}

// ✅ Separar
public void processar() {
    validarRegrasDeNegocio();
    atualizarEstoque();
    notificarUsuario();
}

private void atualizarEstoque() {
    for (Item item : itens) {
        if (item.temQuantidadeDispon()) {
            estoque.baixar(item.getQuantidade());
        }
    }
}
```

### Sem Efeitos Colaterais

```java
// ❌ Surpresa
public boolean validarUsuario(String login, String senha) {
    // Valida...
    logarAcesso(login);  // Efeito colateral!
    return true;
}

// ✅ Previsível
public boolean validarUsuario(String login, String senha) {
    return login != null && senha != null;
}

public void registrarAcesso(String login) {
    // Separado
}
```

## 📦 Comentários

```java
// ❌ Comentários desnecessários
// Retorna o nome do usuário
public String getNome() {
    return nome;
}

// ❌ Comentário mentiroso
// Sempre retorna true
public boolean processar() {
    // Na verdade pode lançar exceção
}

// ✅ Comentário explicando "porquê"
// workaround para bug JDK-8234567
if (System.getProperty("os.name").contains("Windows")) {
    // ...
}

// ✅ Comentário de intenção
// Usa bubble sort porque lista é pequena (< 10 itens)
// e evitar overhead de alocação do TimSort
for (int i = 0; i < arr.length; i++) {
    // ...
}

// JavaDoc para APIs públicas
/**
 * Calcula o salário líquido com descontos de INSS e IR.
 * 
 * @param salarioBruto salário base do funcionário
 * @return salário líquido após descontos
 * @throws IllegalArgumentException se salarioBruto for negativo
 */
public BigDecimal calcularSalarioLiquido(BigDecimal salarioBruto) {
    // ...
}
```

## 🧹 Objetos e Estruturas de Dados

```java
// ❌ Expondo implementação
public class Pedido {
    public List<Item> getItens() { return itens; }
    // Cliente pode modificar lista interna!
}

// ✅ Comportamento, não dados
public class Pedido {
    public void adicionarItem(Item item) { }
    public void removerItem(Long itemId) { }
    public BigDecimal total() { }
    public int quantidadeDeItens() { }
}

// DTOs são exceção (dados puros)
public record CriarPedidoRequest(
    Long usuarioId,
    List<ItemRequest> itens
) { }
```

## 🚫 Tratamento de Erros

```java
// ❌ Retorna null
public Usuario buscar(Long id) {
    if (naoEncontrado) return null;
    return usuario;
}

// Cliente esquece de verificar null → NPE

// ✅ Lança exceção ou Optional
public Usuario buscar(Long id) {
    return repository.findById(id)
        .orElseThrow(() -> new NotFoundException("Usuário não encontrado"));
}

public Optional<Usuario> buscar(Long id) {
    return repository.findById(id);
}
```

## 🧪 Código de Teste

```java
// ❌ Hard to test
public class PedidoService {
    private final EmailSender email = new EmailSender();  // Hard to mock
    
    public void finalizar(Pedido pedido) {
        email.enviar(pedido.getUsuarioEmail(), "Pedido finalizado");
    }
}

// ✅ Testable
public class PedidoService {
    private final EmailSender email;
    
    public PedidoService(EmailSender email) {
        this.email = email;
    }
    
    public void finalizar(Pedido pedido) {
        email.enviar(pedido.getUsuarioEmail(), "Pedido finalizado");
    }
}

// Teste
@Test
void deveEnviarEmailAoFinalizarPedido() {
    EmailSender emailMock = mock(EmailSender.class);
    PedidoService service = new PedidoService(emailMock);
    
    Pedido pedido = new Pedido("joao@email.com");
    service.finalizar(pedido);
    
    verify(emailMock).enviar("joao@email.com", "Pedido finalizado");
}
```

## 🎯 Boas Práticas

- Nomes descritivos e intencionais
- Funções curtas (< 20 linhas)
- Uma responsabilidade por função
- Sem efeitos colaterais surpresa
- Comentários explicam "porquê", não "o quê"
- Prefira exceções a retornar null
- Lei de Demeter (fale só com amigos)
- Tell, Don't Ask
- Código limpo é código testável

## 🔗 Relacionado

- [[01 - SOLID Principles]]
- [[03 - Design Patterns]]
- <!-- [[Refatoração]] - arquivo a criar -->
