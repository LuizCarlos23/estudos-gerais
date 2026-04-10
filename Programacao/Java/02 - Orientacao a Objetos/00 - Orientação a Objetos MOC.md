# Orientação a Objetos

> [[00 - Java MOC]] | [[00 - Fundamentos MOC]] | [[00 - Collections e Generics MOC]]

Visão geral de OOP em Java.

## 📚 Tópicos

1. [[01 - Classes e Objetos]]
2. [[02 - Herança e Polimorfismo]]
3. [[03 - Interfaces e Classes Abstratas]]
4. [[04 - Encapsulamento e Composição]]
5. [[05 - Modificadores e Controle de Acesso]]

## 🎯 Pilares do OOP

| Pilar | Descrição |
|-------|-----------|
| **Encapsulamento** | Esconder detalhes internos, expor via métodos |
| **Herança** | Classes derivadas herdam comportamento |
| **Polimorfismo** | Múltiplas formas, mesma interface |
| **Abstração** | Focar no essencial, ignorar detalhes |

## 💡 Conceito Central

```java
// Classe = molde
public class Pessoa {
    // Estado (atributos)
    private String nome;
    private int idade;
    
    // Comportamento (métodos)
    public void apresentar() {
        System.out.println("Olá, sou " + nome);
    }
}

// Objeto = instância
Pessoa p = new Pessoa();
```

## 🔗 Relacionado

- [[01 - Classes e Objetos]] - Comece aqui
- [[02 - Herança e Polimorfismo]]
- [[03 - Interfaces e Classes Abstratas]]
