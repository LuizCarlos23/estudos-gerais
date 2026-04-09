---
aliases:
  - "Introdução ao Java e JVM"
---
# Introdução ao Java e JVM

> [[Fundamentos MOC]] | [[Variáveis e Tipos de Dados]]

## 📖 História

- Criado por **James Gosling** na Sun Microsystems (1995)
- Originalmente chamado de "Oak"
- Sun foi comprada pela Oracle (2010)
- Versões LTS recentes: 8, 11, 17, 21

## 🏗️ Ecossistema Java

### JDK, JRE e JVM

```
┌─────────────────────────────────┐
│            JDK                   │
│  ┌──────────────────────────┐   │
│  │          JRE              │   │
│  │  ┌────────────────────┐  │   │
│  │  │       JVM          │  │   │
│  │  └────────────────────┘  │   │
│  │  + Bibliotecas Padrão     │   │
│  └──────────────────────────┘   │
│  + Compilador (javac)           │
│  + Debuger (jdb)                │
│  + Ferramentas                  │
└─────────────────────────────────┘
```

| Componente | Descrição |
|------------|-----------|
| **JVM** | Executa bytecode, faz JIT compilation, garbage collection |
| **JRE** | JVM + bibliotecas padrão (runtime) |
| **JDK** | JRE + ferramentas de desenvolvimento |

## 🔄 Ciclo de Vida

```mermaid
Código Fonte (.java)
       ↓ [javac]
   Bytecode (.class)
       ↓ [JVM carrega]
   Class Loader
       ↓
   Bytecode Verifier
       ↓
   JIT Compiler (HotSpot)
       ↓
   Código Nativo (CPU)
```

## 💡 Características da JVM

### HotSpot C1 e C2
- **C1 (Client)**: Compilação rápida, menos otimizada
- **C2 (Server)**: Compilação lenta, altamente otimizada
- **Tiered Compilation**: Usa ambos estrategicamente

### Garbage Collection
- Gerencia memória automaticamente
- Tipos: G1GC (default), ZGC, Shenandoah
- Gerações: Young (Eden, Survivor), Old

### Platform Independence
```
Windows:  .class → JVM Windows → x86
Linux:    .class → JVM Linux   → x86/ARM
Mac:      .class → JVM macOS   → x86/ARM
```

## 📦 Versões do Java

| Versão | Ano | Features Notáveis |
|--------|-----|-------------------|
| 8 | 2014 | Lambdas, Streams, Optional |
| 9 | 2017 | Module System, JShell |
| 10 | 2018 | var (local) |
| 11 | 2018 | LTS, HttpClient, String API |
| 14 | 2020 | Records (preview), Switch |
| 16 | 2021 | Records, Pattern Matching |
| **17** | **2021** | **LTS, Sealed Classes, Pattern Matching** |
| 19-20 | 2022-23 | Virtual Threads (preview), Scoped Values |
| **21** | **2023** | **LTS, Virtual Threads, Records, Sequenced Collections** |

## 🛠️ Instalação e Setup

### Verificar versão
```bash
java -version
javac -version
```

### SDKMAN! (Linux/Mac)
```bash
curl -s "https://get.sdkman.io" | bash
sdk install java 21.0.2-tem
sdk default java 21.0.2-tem
```

## 🎯 Boas Práticas

- Use sempre versões **LTS** para produção (17, 21)
- Mantenha o JDK atualizado
- Configure `JAVA_HOME` corretamente
- Use IDEs modernas (IntelliJ, VS Code + Extensions)

## 🔗 Relacionado

- [[Variáveis e Tipos de Dados]]
- [[Java Moderno 17-21]]
