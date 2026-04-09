---
aliases:
  - "Controle de Fluxo"
---
# Controle de Fluxo

> [[Operadores]] | [[Métodos e Escopo]]

## 📖 Estruturas de Controle

Controlam a ordem de execução do código.

## 1️⃣ Condicionais

### if / else if / else

```java
int idade = 20;

if (idade >= 18) {
    System.out.println("Maior de idade");
} else if (idade >= 16) {
    System.out.println("Voto opcional");
} else {
    System.out.println("Menor de idade");
}
```

### Operador Ternário

```java
int nota = 75;
String resultado = nota >= 60 ? "Aprovado" : "Reprovado";
```

### Switch Tradicional

```java
int dia = 3;
String nomeDia;

switch (dia) {
    case 1:
        nomeDia = "Domingo";
        break;
    case 2:
        nomeDia = "Segunda";
        break;
    case 3:
        nomeDia = "Terça";
        break;
    default:
        nomeDia = "Outro dia";
}
```

### Switch Expression (Java 14+)

```java
// Com seta (sem fall-through)
String nomeDia = switch (dia) {
    case 1 -> "Domingo";
    case 2 -> "Segunda";
    case 3 -> "Terça";
    default -> "Outro dia";
};

// Com bloco de código
String tipoDia = switch (dia) {
    case 1, 7 -> {
        System.out.println("Fim de semana");
        yield "Livre";
    }
    case 2, 3, 4, 5, 6 -> {
        System.out.println("Dia útil");
        yield "Trabalho";
    }
    default -> "Inválido";
};
```

### Switch Pattern Matching (Java 21)

```java
Object obj = getValor();

String tipo = switch (obj) {
    case Integer i -> "Número inteiro: " + i;
    case Double d -> "Número decimal: " + d;
    case String s -> "Texto: " + s;
    case null -> "Valor nulo";
    default -> "Tipo desconhecido";
};

// Com guards (Java 21)
String classificar = switch (nota) {
    case Integer n when n >= 90 -> "A";
    case Integer n when n >= 80 -> "B";
    case Integer n when n >= 70 -> "C";
    case Integer n when n >= 60 -> "D";
    default -> "F";
};
```

## 2️⃣ Loops

### for

```java
// for tradicional
for (int i = 0; i < 5; i++) {
    System.out.println(i);  // 0, 1, 2, 3, 4
}

// Múltiplas variáveis
for (int i = 0, j = 10; i < j; i++, j--) {
    System.out.println(i + " - " + j);
}

// Loop infinito
for (;;) {
    // para sempre com break
    if (condicao) break;
}
```

### Enhanced for (for-each)

```java
String[] nomes = {"Ana", "Bob", "Carol"};

// Array
for (String nome : nomes) {
    System.out.println(nome);
}

// Collections
List<String> lista = List.of("A", "B", "C");
for (String item : lista) {
    System.out.println(item);
}
```

### while

```java
int contador = 0;

while (contador < 5) {
    System.out.println(contador);
    contador++;
}

// leitura de arquivo
BufferedReader reader = new BufferedReader(new FileReader("arquivo.txt"));
String linha;
while ((linha = reader.readLine()) != null) {
    processar(linha);
}
```

### do-while

```java
int opcao;
Scanner scanner = new Scanner(System.in);

do {
    System.out.print("Escolha (0 para sair): ");
    opcao = scanner.nextInt();
    processar(opcao);
} while (opcao != 0);
// Executa pelo menos uma vez
```

## 3️⃣ Comandos de Desvio

### break

```java
// Sair do loop
for (int i = 0; i < 100; i++) {
    if (i == 10) break;  // Para no 10
}

// Labeled break (break nomeado)
externo: for (int i = 0; i < 10; i++) {
    for (int j = 0; j < 10; j++) {
        if (i * j > 50) {
            break externo;  // Sai de ambos loops
        }
    }
}
```

### continue

```java
// Pular iteração
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) continue;  // Pula pares
    System.out.println(i);  // 1, 3, 5, 7, 9
}
```

### return

```java
int somar(int a, int b) {
    return a + b;  // Retorna e sai do método
}
```

## 4️⃣ Enhanced Switch com Loops

```java
// Java 21 - switch com loops no yield
String resultado = switch (lista.size()) {
    case 0 -> "Vazia";
    case int n when n < 10 -> {
        StringBuilder sb = new StringBuilder();
        for (var item : lista) {
            sb.append(item).append(", ");
        }
        yield sb.toString();
    }
    default -> "Lista grande";
};
```

## 📊 Comparação de Loops

| Loop | Quando usar |
|------|-------------|
| `for` | Número conhecido de iterações |
| `for-each` | Iterar coleções/arrays |
| `while` | Número desconhecido, teste no início |
| `do-while` | Executar pelo menos uma vez |

## 🎯 Boas Práticas

- Prefira **switch expression** ao invés de switch statement
- Use **for-each** ao invés de for com índice
- Evite **labeled breaks** excessivos (difícil leitura)
- Use **pattern matching** no switch para código mais limpo
- Prefira **Streams** para operações complexas em coleções
- Mantenha blocos curtos e legíveis

## 📝 Exercício Rápido

```java
// FizzBuzz com Java 21
for (int i = 1; i <= 100; i++) {
    String resultado = switch (0) {
        case _ when i % 15 == 0 -> "FizzBuzz";
        case _ when i % 3 == 0 -> "Fizz";
        case _ when i % 5 == 0 -> "Buzz";
        default -> String.valueOf(i);
    };
    System.out.println(resultado);
}
```

## 🔗 Relacionado

- [[Métodos e Escopo]]
- [[Arrays e Strings Básicas]]
