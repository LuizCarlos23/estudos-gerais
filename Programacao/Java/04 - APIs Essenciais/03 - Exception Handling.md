---
aliases:
  - "Exception Handling"
---
# Exception Handling

> [[APIs Essenciais MOC]] | [[Fundamentos MOC]]

## 📖 O que são Exceptions?

Exceptions são eventos que indicam **condições anormais** durante a execução.

## 🏗️ Hierarquia

```
Throwable
  ├─ Error (problemas graves da JVM)
  │    ├─ OutOfMemoryError
  │    ├─ StackOverflowError
  │    └─ VirtualMachineError
  └─ Exception (problemas recuperáveis)
       ├─ RuntimeException (unchecked)
       │    ├─ NullPointerException
       │    ├─ IllegalArgumentException
       │    ├─ IllegalStateException
       │    ├─ IndexOutOfBoundsException
       │    └─ ClassCastException
       └─ Checked Exceptions
            ├─ IOException
            ├─ SQLException
            ├─ InterruptedException
            └─ ParseException
```

## 📊 Checked vs Unchecked

| Tipo | Verificação | Exemplo | Quando usar |
|------|-------------|---------|-------------|
| **Checked** | Compile-time | IOException | Condição recuperável |
| **Unchecked** | Runtime | NullPointerException | Bug de programação |
| **Error** | Runtime | OutOfMemoryError | Problema da JVM |

### Checked Exceptions

**Devem** ser tratadas ou declaradas.

```java
// Tratar
try {
    FileReader file = new FileReader("arquivo.txt");
} catch (FileNotFoundException e) {
    System.err.println("Arquivo não encontrado: " + e.getMessage());
}

// Ou declarar
public void lerArquivo() throws IOException {
    FileReader file = new FileReader("arquivo.txt");
}

// Ou ambos
public void processar() throws IOException {
    try {
        lerArquivo();
    } catch (FileNotFoundException e) {
        log.error("Arquivo não existe", e);
        throw new IOException("Erro ao ler", e);
    }
}
```

### Unchecked Exceptions

Não precisam ser declaradas.

```java
// RuntimeExceptions não precisam de try-catch
int resultado = Integer.parseInt("abc");  // NumberFormatException

List<String> lista = List.of("A");
lista.add("B");  // UnsupportedOperationException

String texto = null;
texto.length();  // NullPointerException
```

## 🔧 try-catch-finally

```java
try {
    // Código que pode lançar exceção
    conectarBanco();
    executarQuery();
} catch (SQLException e) {
    // Tratar exceção específica
    log.error("Erro no banco", e);
} catch (Exception e) {
    // Capturar qualquer exceção
    log.error("Erro inesperado", e);
} finally {
    // Sempre executa (com ou sem exceção)
    fecharConexao();
}
```

### Multi-catch (Java 7+)

```java
try {
    // código
} catch (IOException | SQLException e) {
    // Trata ambas juntas (se lógica for mesma)
    log.error("Erro de I/O ou banco", e);
}
```

### try-with-resources (Java 7+)

Fecha recursos automaticamente.

```java
// AutoCloseable fecha automaticamente
try (FileReader reader = new FileReader("arquivo.txt");
     BufferedReader br = new BufferedReader(reader)) {
    
    String linha = br.readLine();
    // Não precisa de finally para fechar
    
} catch (IOException e) {
    log.error("Erro lendo arquivo", e);
}
// reader e br são fechados automaticamente

// Custom AutoCloseable
try (MeuRecurso recurso = new MeuRecurso()) {
    recurso.usar();
}
```

## 🏭 Criando Exceptions Customizadas

```java
// Checked
public class DadosNaoEncontradosException extends Exception {
    public DadosNaoEncontradosException(String mensagem) {
        super(mensagem);
    }
    
    public DadosNaoEncontradosException(String mensagem, Throwable causa) {
        super(mensagem, causa);
    }
}

// Unchecked
public class RegraNegocioException extends RuntimeException {
    public RegraNegocioException(String mensagem) {
        super(mensagem);
    }
}

// Com record (Java 16+)
public record ErroDTO(String campo, String mensagem) {}

public class ValidacaoException extends RuntimeException {
    private final List<ErroDTO> erros;
    
    public ValidacaoException(List<ErroDTO> erros) {
        super("Erro de validação");
        this.erros = erros;
    }
    
    public List<ErroDTO> getErros() {
        return erros;
    }
}
```

### Uso

```java
public void processar(String id) throws DadosNaoEncontradosException {
    var dados = buscar(id);
    if (dados == null) {
        throw new DadosNaoEncontradosException("ID não encontrado: " + id);
    }
}

// Chamada
try {
    processar("123");
} catch (DadosNaoEncontradosException e) {
    log.error(e.getMessage(), e);
    throw new RegraNegocioException("Falha no processamento", e);
}
```

## 🔗 Encadeamento (Wrapping)

```java
try {
    carregarConfiguracao();
} catch (IOException e) {
    // Encadeia exceção (preserva stack trace original)
    throw new ConfiguracaoException("Falha ao carregar config", e);
}
```

## ⚡ Suppressed Exceptions

```java
try (RecursoA a = new RecursoA();
     RecursoB b = new RecursoB()) {
    a.fazerAlgo();
    b.fazerAlgo();  // Lança exceção
} catch (Exception e) {
    // Pode ter exceções suprimidas do close()
    for (Throwable suppressed : e.getSuppressed()) {
        log.warn("Suprimida", suppressed);
    }
}
```

## 🎯 Exceptions Comuns

| Exception | Causa |
|-----------|-------|
| `NullPointerException` | Acessar método/property de null |
| `IllegalArgumentException` | Argumento inválido |
| `IllegalStateException` | Estado inadequado |
| `UnsupportedOperationException` | Operação não suportada |
| `IndexOutOfBoundsException` | Índice inválido |
| `ClassCastException` | Casting inválido |
| `ConcurrentModificationException` | Modificar coleção durante iteração |
| `NumberFormatException` | Parsing numérico falhou |

## 🚫 Anti-patterns

### Engolir exceção

```java
// ❌ RUIM
try {
    fazerAlgo();
} catch (Exception e) {
    // Silenciar
}

// ❌ RUIM
try {
    fazerAlgo();
} catch (Exception e) {
    e.printStackTrace();  // Só imprime, não trata
}
```

### Catch genérico demais

```java
// ❌ RUIM
try {
    // 100 linhas de código
} catch (Exception e) {
    // Pega TUDO
}

// ✅ BOM
try {
    // Código específico
} catch (IOException e) {
    // Tratar I/O
} catch (SQLException e) {
    // Tratar banco
}
```

### Return null

```java
// ❌ RUIM
public List<String> buscar() {
    if (erro) return null;
    return lista;
}

// ✅ BOM
public List<String> buscar() {
    if (erro) return List.of();  // Vazio
    return lista;
}

// ✅ BOM (com Optional)
public Optional<String> buscar(String id) {
    return Optional.ofNullable(resultado);
}
```

## 🎯 Boas Práticas

- Lançar exceção cedo (fail-fast)
- Catch tarde (só quando pode tratar)
- Prefira unchecked para regras de negócio
- Use checked para condições recuperáveis
- Sempre inclua mensagem clara
- Encadeie exceções para preservar causa
- Use try-with-resources para recursos
- Não engula exceções
- Documente exceções em JavaDoc

## 🔗 Relacionado

- [[APIs Essenciais MOC]]
- [[Optional]]
- [[Boas Práticas e Padrões]]
