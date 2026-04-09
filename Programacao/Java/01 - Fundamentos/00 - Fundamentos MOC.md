# Fundamentos do Java

Visão geral dos fundamentos do Java, do "Hello World" até conceitos intermediários.

## 📚 Tópicos

1. [[01 - Introdução ao Java e JVM]]
2. [[02 - Variáveis e Tipos de Dados]]
3. [[03 - Operadores]]
4. [[04 - Controle de Fluxo]]
5. [[05 - Arrays e Strings Básicas]]
6. [[06 - Métodos e Escopo]]

## 🚀 Introdução Rápida

Java é uma linguagem:
- **Orientada a objetos**
- **Fortemente tipada**
- **Compilada e interpretada** (bytecode → JVM)
- **"Write Once, Run Anywhere"**

### Hello World

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Olá, Mundo!");
    }
}
```

### Como funciona

```
.java (código fonte) → javac → .class (bytecode) → JVM → Código nativo
```

## 🔑 Pontos Chave

- **JVM**: Máquina Virtual Java (executa o bytecode)
- **JRE**: Ambiente de Execução (JVM + bibliotecas)
- **JDK**: Kit de Desenvolvimento (JRE + compilador + ferramentas)
- Todo arquivo `.java` público deve ter o nome igual ao da classe
- `main` é o ponto de entrada: `public static void main(String[] args)`

## 📝 Notas

- Java é **case sensitive**
- Convenção: `camelCase` para variáveis/métodos, `PascalCase` para classes
- Statements terminam com `;`
- Blocos usam `{}`
