# Moduł 5: Bazy Danych — SQL Server, SSMS, EF Core 10, Dapper i PostgreSQL

- **Budżet czasu:** `30h`
- **Wymagania wstępne:** Zaliczony **Moduł 3** (zalecany **Moduł 4**)
- **Cel modułu:** Zaawansowana praca z SQL Server i SSMS (T-SQL, plany zapytań, indeksy), modelowanie i migracje w **EF Core 10**, unikanie N+1, transakcje i współbieżność optymistyczna (`RowVersion`), hybryda z **Dapperem** oraz znajomość różnic z **PostgreSQL**.
- **Przyrost w projekcie CampaignForge:** `CampaignForge.Infrastructure` — pełne mapowania Fluent API, migracje SQL Server, zoptymalizowane indeksy i raporty analityczne w Dapperze.

## Struktura katalogu modułu
- `lessons/` — materiały lekcyjne (`5.1`–`5.8`)
- `exercises/` — ćwiczenia SQL i EF Core
- `exam/` — egzamin modułowy i arkusz Code Review

## Lista kontrolna lekcji
- [ ] `5.1` SQL Server, SSMS i zaawansowany T-SQL (CTEs, funkcje okna, `MERGE`, porównanie z Teradatą)
- [ ] `5.2` Entity Framework Core 10 — `DbContext`, Fluent API (`IEntityTypeConfiguration<T>`) i relacje
- [ ] `5.3` Migracje schematu bazy — code-first, migracje zespołowe, skrypty SQL i seedowanie danych
- [ ] `5.4` LINQ to Entities pod maską — tłumaczenie na SQL, Change Tracker, `AsNoTracking()`, problem N+1
- [ ] `5.5` Transakcje, poziomy izolacji (Read Committed, Snapshot), współbieżność optymistyczna (`RowVersion`)
- [ ] `5.6` Wydajność SQL Server — indeksy (Clustered/Non-Clustered/Covering) i analiza Query Execution Plans w SSMS
- [ ] `5.7` **Dapper** jako micro-ORM — szybkie zapytania raportowe, procedury składowane, hybryda EF Core + Dapper
- [ ] `5.8` **PostgreSQL** jako alternatywny silnik — różnice wobec T-SQL, typy `jsonb` i obsługa wielobazowości
- [ ] **Egzamin Modułu 5 + Code Review**
