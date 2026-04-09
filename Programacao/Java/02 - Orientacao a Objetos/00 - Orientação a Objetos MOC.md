---
aliases:
  - Orientação a Objetos MOC
---
# Orientação a Objetos

> [[Java MOC]] | [[Fundamentos MOC]] | [[Collections e Generics]]

Visão geral de OOP em Java.

## 📚 Tópicos

1. [[Classes e Objetos]]
2. [[Herança e Polimorfismo]]
3. [[Interfaces e Classes Abstrtas]]
4. [[Encapsulamento e Composição]]
5. [[Modificadores e Controle de Acesso]]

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

- [[Classes e Objetos]] - Comece aqui
- [[Herança e Polimorfismo]]
- [[Interfaces e Classes Abstratas]]
