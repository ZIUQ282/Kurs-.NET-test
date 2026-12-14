# Moduł 6: Testowanie, Jakość Kodu, Refaktoryzacja, Debugowanie i Profilowanie

- **Budżet czasu:** `22h`
- **Wymagania wstępne:** Zaliczone **Moduł 4** oraz **Moduł 5**
- **Cel modułu:** Pisanie skutecznych testów jednostkowych (**xUnit + NSubstitute**, z czytaniem **Moq**), prawdziwych testów integracyjnych API/DB (**WebApplicationFactory + Testcontainers SQL Server**), refaktoryzacja, Code Review oraz diagnoza wydajności/pamięci (`dotnet-counters`, `dotnet-trace`, `BenchmarkDotNet`).
- **Przyrost w projekcie CampaignForge:** `CampaignForge.UnitTests`, `CampaignForge.IntegrationTests` oraz `.editorconfig` i analizatory Roslyn.

## Struktura katalogu modułu
- `lessons/` — materiały lekcyjne (`6.1`–`6.6`)
- `exercises/` — ćwiczenia z testowania i profilowania
- `exam/` — egzamin modułowy i arkusz Code Review

## Lista kontrolna lekcji
- [ ] `6.1` Testy jednostkowe z **xUnit** — wzorzec AAA, `[Fact]`, `[Theory]`, testowanie reguł brzegowych
- [ ] `6.2` Izolacja zależności — Test Doubles i **NSubstitute** (wraz z rozpoznawaniem składni **Moq**)
- [ ] `6.3` Testy integracyjne API i baz danych — `WebApplicationFactory` + **Testcontainers** (dlaczego unikamy `EF InMemory`)
- [ ] `6.4` Testowanie walidatorów, kontraktów API i reguł architektury
- [ ] `6.5` Refaktoryzacja, Code Review, konwencje `.editorconfig` i analizatory statyczne Roslyn
- [ ] `6.6` Debugowanie zaawansowane i profilowanie wydajności/pamięci (`dotnet-counters`, `dotnet-trace`, `BenchmarkDotNet`)
- [ ] **Egzamin Modułu 6 + Code Review**
