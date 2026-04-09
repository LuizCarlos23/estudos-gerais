---
aliases:
  - "Date e Time API"
---
# Date e Time API

> [[APIs Essenciais MOC]] | [[Fundamentos MOC]]

## 📖 java.time (Java 8+)

API moderna para data e hora, **imutável** e **thread-safe**.

## 🕐 Principais Classes

| Classe | Descrição | Exemplo |
|--------|-----------|---------|
| `LocalDate` | Só data | 2024-04-09 |
| `LocalTime` | Só hora | 14:30:00 |
| `LocalDateTime` | Data + hora | 2024-04-09T14:30:00 |
| `ZonedDateTime` | Data + hora + timezone | 2024-04-09T14:30:00-03:00[America/Sao_Paulo] |
| `Instant` | Timestamp UTC | 2024-04-09T17:30:00Z |
| `Duration` | Diferença em tempo | 2 horas |
| `Period` | Diferença em data | 3 meses |
| `YearMonth` | Ano + mês | 2024-04 |
| `MonthDay` | Mês + dia | --04-09 |

## 📅 LocalDate

```java
// Criar
LocalDate hoje = LocalDate.now();
LocalDate data = LocalDate.of(2024, 4, 9);
LocalDate data2 = LocalDate.parse("2024-04-09");
LocalDate data3 = LocalDate.of(2024, Month.APRIL, 9);

// Informações
data.getYear();           // 2024
data.getMonth();          // APRIL
data.getMonthValue();     // 4
data.getDayOfMonth();     // 9
data.getDayOfWeek();      // TUESDAY
data.lengthOfMonth();     // 30
data.isLeapYear();        // true

// Manipulação (imutável, retorna novo)
data.plusDays(5);         // 2024-04-14
data.plusMonths(2);       // 2024-06-09
data.plusWeeks(1);        // 2024-04-16
data.plusYears(1);        // 2025-04-09

data.minusDays(10);       // 2024-03-30
data.minusMonths(1);      // 2024-03-09

data.withDayOfMonth(1);   // Primeiro dia
data.withMonth(1);        // 2024-01-09
data.with(TemporalAdjusters.firstDayOfMonth());   // 2024-04-01
data.with(TemporalAdjusters.lastDayOfMonth());    // 2024-04-30
data.with(TemporalAdjusters.next(DayOfWeek.MONDAY)); // Próxima segunda
data.with(TemporalAdjusters.previous(DayOfWeek.FRIDAY)); // Sexta passada

// Comparação
data.isAfter(hoje);       // false
data.isBefore(hoje);      // false
data.isEqual(hoje);       // true

// Formatação
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd/MM/yyyy");
String formatado = data.format(fmt);  // 09/04/2024
LocalDate parsed = LocalDate.parse("09/04/2024", fmt);

// Formatador brasileiro
DateTimeFormatter br = DateTimeFormatter.ofPattern("dd/MM/yyyy");
```

## ⏰ LocalTime

```java
// Criar
LocalTime agora = LocalTime.now();
LocalTime hora = LocalTime.of(14, 30, 0);
LocalTime hora2 = LocalTime.parse("14:30:00");

// Informações
hora.getHour();           // 14
hora.getMinute();         // 30
hora.getSecond();         // 0

// Manipulação
hora.plusHours(2);        // 16:30
hora.plusMinutes(45);     // 15:15
hora.minusSeconds(30);    // 14:29:30

hora.withHour(9);         // 09:30:00
hora.withMinute(0);       // 14:00:00

// Comparação
hora.isAfter(LocalTime.of(12, 0));  // true
hora.isBefore(LocalTime.of(18, 0)); // true

// Formatação
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("HH:mm");
hora.format(fmt);  // 14:30
```

## 📅 LocalDateTime

```java
// Criar
LocalDateTime agora = LocalDateTime.now();
LocalDateTime dt = LocalDateTime.of(2024, 4, 9, 14, 30);
LocalDateTime dt2 = LocalDate.of(2024, 4, 9).atTime(14, 30);
LocalDateTime dt3 = LocalTime.of(14, 30).atDate(LocalDate.of(2024, 4, 9));

// Converter
LocalDateTime dt = LocalDateTime.parse("2024-04-09T14:30:00");
LocalDate data = dt.toLocalDate();
LocalTime hora = dt.toLocalTime();

// Manipulação (igual LocalDate/LocalTime)
dt.plusHours(3);
dt.minusDays(7);
dt.with(TemporalAdjusters.firstDayOfMonth());
```

## 🌍 ZonedDateTime e Timezones

```java
// Timezone atual
ZoneId zonaPadrao = ZoneId.systemDefault();  // America/Sao_Paulo

// Criar com timezone
ZonedDateTime zdt = ZonedDateTime.now();
ZonedDateTime zdt2 = ZonedDateTime.of(
    LocalDateTime.of(2024, 4, 9, 14, 30),
    ZoneId.of("America/Sao_Paulo")
);

// Todas zonas
Set<String> zonas = ZoneId.getAvailableZoneIds();

// Converter
ZonedDateTime sp = ZonedDateTime.now(ZoneId.of("America/Sao_Paulo"));
ZonedDateTime ny = sp.withZoneSameInstant(ZoneId.of("America/New_York"));

// Instant (UTC)
Instant instant = Instant.now();
ZonedDateTime zdt = instant.atZone(ZoneId.of("America/Sao_Paulo"));
Instant instant2 = zdt.toInstant();

// Off-set
ZoneOffset offset = ZoneOffset.of("-03:00");
OffsetDateTime odt = OffsetDateTime.now(offset);
```

## ⏱️ Duration e Period

```java
// Duration (tempo: horas, minutos, segundos)
Duration duracao = Duration.between(
    LocalTime.of(9, 0),
    LocalTime.of(17, 30)
);
duracao.toHours();        // 8
duracao.toMinutes();      // 510
duracao.toSeconds();      // 30600

Duration duasHoras = Duration.ofHours(2);
Duration trintaMin = Duration.ofMinutes(30);

// Period (data: anos, meses, dias)
Period periodo = Period.between(
    LocalDate.of(1990, 1, 1),
    LocalDate.of(2024, 4, 9)
);
periodo.getYears();       // 34
periodo.getMonths();      // 3
periodo.getDays();        // 8

Period umMes = Period.ofMonths(1);
Period umaSemana = Period.ofWeeks(1);
Period umAno = Period.ofYears(1);
```

## 🧮 ChronoUnit

```java
// Diferença entre datas
long dias = ChronoUnit.DAYS.between(
    LocalDate.of(2024, 1, 1),
    LocalDate.of(2024, 12, 31)
);

long meses = ChronoUnit.MONTHS.between(data1, data2);
long anos = ChronoUnit.YEARS.between(data1, data2);
long horas = ChronoUnit.HOURS.between(hora1, hora2);
long minutos = ChronoUnit.MINUTES.between(hora1, hora2);

// Truncar
LocalTime hora = LocalTime.of(14, 35, 45);
hora.truncatedTo(ChronoUnit.HOURS);    // 14:00
hora.truncatedTo(ChronoUnit.MINUTES);  // 14:35
```

## 📝 Formatação Avançada

```java
// Padrões
DateTimeFormatter fmt1 = DateTimeFormatter.ofPattern("dd/MM/yyyy");
DateTimeFormatter fmt2 = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
DateTimeFormatter fmt3 = DateTimeFormatter.ofPattern("EEEE, d 'de' MMMM 'de' yyyy", Locale.of("pt", "BR"));

// Predefinidos
DateTimeFormatter ISO_DATE = DateTimeFormatter.ISO_DATE;  // 2024-04-09
DateTimeFormatter ISO_LOCAL_DATE_TIME = DateTimeFormatter.ISO_LOCAL_DATE_TIME;  // 2024-04-09T14:30:00
DateTimeFormatter RFC_1123_DATE_TIME = DateTimeFormatter.RFC_1123_DATE_TIME;  // Tue, 9 Apr 2024 ...

// Formatação customizada
LocalDate data = LocalDate.of(2024, 4, 9);
data.format(fmt3);  // "terça-feira, 9 de abril de 2024"

// Parsing
LocalDate parsed = LocalDate.parse("09/04/2024", fmt1);
```

## ⚠️ Pontos Importantes

### Imutabilidade

```java
LocalDate data = LocalDate.of(2024, 4, 9);
data.plusDays(1);          // data NÃO muda (imutável!)
LocalDate nova = data.plusDays(1);  // nova = 2024-04-10
```

### Comparação

```java
// Comparar datas
data1.equals(data2);       // Igualdade
data1.isAfter(data2);      // Depois
data1.isBefore(data2);     // Antes
data1.isEqual(data2);      // Igual

// Comparator
data1.compareTo(data2);
```

### java.util.Date → java.time

```java
// Legacy → Moderno
Date date = new Date();
Instant instant = date.toInstant();
LocalDate data = date.toInstant()
    .atZone(ZoneId.systemDefault())
    .toLocalDate();

// Moderno → Legacy
Date date2 = Date.from(instant);
```

## 🎯 Boas Práticas

- Sempre use `java.time.*` (Java 8+), evite `java.util.Date`
- Use `LocalDate` para datas sem hora
- Use `LocalDateTime` quando precisar de ambos
- Use `ZonedDateTime` para timezones
- Use `Instant` para timestamps UTC
- Use `Duration` para tempo, `Period` para datas
- Imutáveis: sempre reatribua após manipulação
- Use `TemporalAdjusters` para ajustes comuns

## 🔗 Relacionado

- [[APIs Essenciais MOC]]
- [[Optional]]
- [[Exception Handling]]
