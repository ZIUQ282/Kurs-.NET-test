# Moduł 3: Asynchroniczność, DI, Konfiguracja, Logowanie i Architektura

- **Budżet czasu:** `22h`
- **Wymagania wstępne:** Zaliczony **Moduł 2**
- **Cel modułu:** Bezpieczne programowanie asynchroniczne (`async/await`, `CancellationToken`, `Channel<T>`), zarządzanie cyklem życia w DI, Options Pattern, logowanie strukturalne (**Serilog**) oraz świadoma organizacja warstw i ocena narzędzi (**Mapperly/AutoMapper**, własny dispatcher/**MediatR**).
- **Przyrost w projekcie CampaignForge:** `CampaignForge.Application` — Use Case'y, mapowanie DTO, konfiguracja Generic Host z DI, walidowanymi opcjami, Serilogiem i potokiem importu `Channel<T>`.

## Struktura katalogu modułu
- `lessons/` — materiały lekcyjne (`3.1`–`3.6`)
- `exercises/` — ćwiczenia praktyczne ucznia
- `exam/` — egzamin modułowy i arkusz Code Review

## Lista kontrolna lekcji
- [ ] `3.1` Asynchroniczność (`async`/`await`), `Task`, `ValueTask` i maszyna stanów (kontrast z Pythonem i C++)
- [ ] `3.2` Anulowanie i współbieżność — `CancellationToken`, `Task.WhenAll`, `SemaphoreSlim`, `Channel<T>`
- [ ] `3.3` Dependency Injection — kontener IoC, `Transient`/`Scoped`/`Singleton` i pułapka Captive Dependency
- [ ] `3.4` Konfiguracja aplikacji (`IConfiguration`, Options Pattern, User Secrets, zmienne środowiskowe)
- [ ] `3.5` Logowanie strukturalne — `ILogger<T>`, `LoggerMessage` source generator i **Serilog**
- [ ] `3.6` Architektura aplikacji (.NET Layered, Clean, Vertical Slice) oraz dylematy **Mapperly/AutoMapper** i **MediatR**
- [ ] **Egzamin Modułu 3 + Code Review**
