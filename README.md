# Kompletny Praktyczny Kurs C# 14 i Ekosystemu .NET 10 LTS

> [!IMPORTANT]
> **Status kursu:** Etap 0 — Kompletny Plan Kursu, Architektura Programu i Specyfikacja Projektu Końcowego (oczekiwanie na akceptację planu przed rozpoczęciem **Lekcji 1.1**).  
> **Docelowa platforma:** **.NET 10 LTS** (wsparcie długoterminowe do 14 listopada 2028) oraz język **C# 14** i **Entity Framework Core 10**.  
> **Język dodatkowy:** **Python 3.12+** (FastAPI, Pydantic v2, Pandas, SQLAlchemy 2.0, Pytest).

Kompleksowy, indywidualny program szkoleniowy zaprojektowany tak, aby przeprowadzić Cię od podstaw języka **C#** (z wykorzystaniem Twojego doświadczenia z Pythona, C++, SQL oraz Linuxa) aż do poziomu samodzielnego **Junior .NET Developera**, który rozumie pełny cykl życia oprogramowania: architekturę, backend, bazy danych, bezpieczeństwo, testy, konteneryzację i wdrożenia produkcyjne.

---

## Spis treści tego dokumentu

1. [Profil Ucznia i Założenia Dydaktyczne](#1-profil-ucznia-i-założenia-dydaktyczne)
2. [Mapa Pokrycia 16 Głównych Celów Kursu](#2-mapa-pokrycia-16-głównych-celów-kursu)
3. [Diagram Zależności Między Modułami](#3-diagram-zależności-między-modułami)
4. [Kompletny Spis Treści Kursu (12 Modułów, 73 Lekcje, 274h)](#4-kompletny-spis-treści-kursu-12-modułów-73-lekcje-274h)
5. [Klasyfikacja Technologii — Obowiązkowe, Zalecane i Opcjonalne](#5-klasyfikacja-technologii--obowiązkowe-zalecane-i-opcjonalne)
6. [Harmonogram Nauki dla Osoby Studiującej i Pracującej](#6-harmonogram-nauki-dla-osoby-studiującej-i-pracującej)
7. [Projekt Końcowy „CampaignForge” (Portfolio GitHub)](#7-projekt-końcowy-campaignforge-portfolio-github)
8. [Nawigacja po Dokumentacji Kursu](#8-nawigacja-po-dokumentacji-kursu)

---

## 1. Profil Ucznia i Założenia Dydaktyczne

Kurs został skrojony pod konkretny punkt startowy i zainteresowania ucznia:

- **Języki programowania (C++ i Python):** Nie powtarzamy od zera pętli, zmiennych ani pojęcia funkcji. Tłumaczymy C# przez kontrast: porównujemy zarządzanie pamięcią (GC i `IDisposable` vs RAII/wskaźniki w C++), silne statyczne typowanie i kompilację JIT/AOT (vs dynamiczny Python) oraz model `async/await`.
- **Web bez ciężkiego frontendu (HTML/CSS bez frameworków JS):** Główny nacisk kładziemy na **ASP.NET Core REST API** (Controllers i Minimal APIs). Tam, gdzie budujemy interfejs użytkownika (panel operacyjny kampanii), używamy **Razor Pages / ASP.NET Core MVC** (Server-Side Rendering w czystym HTML + CSS) zamiast Reacta, Angulara czy rozbudowanego JavaScriptu.
- **Bazy danych (SQL, SSMS, start z Teradatą i Aprimo):** Wykorzystujemy Twoją swobodę w SQL. Od razu przechodzimy do profesjonalnych zagadnień w **SQL Server / SSMS** (CTEs, Window Functions, plany zapytań, indeksy, izolacja transakcji), **Entity Framework Core 10** i **Dappera**, a także pokazujemy odpowiedniki dla **PostgreSQL**. Domenę projektu końcowego (MarTech — kampanie i segmentacja) projektujemy w oparciu o realia systemów klasy marketing operations, **wyłącznie na 100% syntetycznych danych** (zero danych z miejsca pracy).
- **Linux, Git, Docker, Cybersecurity i Automatyzacja:** Wykorzystujemy podstawy z technikum i szybko przekuwamy je w praktykę produkcyjną (OWASP Top 10, bezpieczne kontenery, Nginx, GitHub Actions, SSH/systemd, integracja .NET z mikroserwisem Pythonowym).

> [!NOTE]
> **Aktualność technologiczna (stan na grudzień 2026):**  
> Kurs bazuje na **.NET 10 LTS** (wsparcie do 11.2028). W materiałach wyraźnie zaznaczamy zmiany rynkowe: **.NET 8 i .NET 9 zakończyły oficjalne wsparcie w listopadzie 2026**, w nowym ASP.NET Core **Swashbuckle** został zastąpiony natywnym **`Microsoft.AspNetCore.OpenApi` + `Scalar.AspNetCore`**, **Polly v8** integrujemy przez **`Microsoft.Extensions.Http.Resilience`**, a przy **AutoMapper (v15+)**, **MediatR (v13+)** oraz **MassTransit (v9)** omawiamy zmiany licencyjne na model komercyjny i uczymy nowoczesnych, darmowych alternatyw open-source (**Mapperly**, mapowanie jawne, własny dispatcher/source-generated Mediator, **MassTransit v8 / `RabbitMQ.Client`**).

---

## 2. Mapa Pokrycia 16 Głównych Celów Kursu

| # | Główny cel po ukończeniu kursu | Moduły realizujące | Weryfikacja w projekcie **CampaignForge** |
|:-:|:---|:---|:---|
| **1** | Tworzenie aplikacji w C# | `M01`, `M02`, `M03` | Narzędzie CLI i logika domeny w C# 14 / .NET 10 |
| **2** | Projektowanie aplikacji zgodnie z OOP | `M02`, `M03`, `M06` | Bogaty model domenowy (`Customer`, `Segment`, `Campaign`) i zasady SOLID |
| **3** | Tworzenie aplikacji webowych w ASP.NET Core | `M04`, `M07`, `M08` | Panel administracyjny SSR w **Razor Pages** + powiadomienia SignalR |
| **4** | Projektowanie i implementacja REST API | `M04`, `M07`, `M09` | Wersjonowane API (`Controllers` + `Minimal APIs`), `ProblemDetails`, OpenAPI 3.1 + Scalar |
| **5** | Łączenie aplikacji z relacyjnymi bazami danych | `M05`, `M09`, `M10` | Integracja z **SQL Server** (opcjonalnie PostgreSQL) w .NET oraz SQLAlchemy w Pythonie |
| **6** | Korzystanie z EF Core i pisanie zapytań SQL | `M05`, `M06` | Migracje EF Core 10, relacje, indeksy, plany zapytań SSMS i raporty **Dapper** |
| **7** | Projektowanie architektury aplikacji | `M02`, `M03`, `M04`, `M11` | Rozdzielenie warstw `Domain`/`Application`/`Infrastructure`/`Api`, CQRS lite, ADR |
| **8** | Implementacja uwierzytelniania i autoryzacji | `M07` | ASP.NET Core Identity, JWT + Refresh Tokens, OAuth 2.0/OIDC, Role, Claims, Policies |
| **9** | Pisanie testów jednostkowych i integracyjnych | `M06`, `M09` | **xUnit + NSubstitute** (unit) oraz **WebApplicationFactory + Testcontainers** (API/DB) + Pytest |
| **10** | Diagnozowanie błędów i analiza logów | `M03`, `M06`, `M08` | **Serilog**, **OpenTelemetry** (Traces/Metrics), `dotnet-counters`/`dotnet-trace`, debugging |
| **11** | Konteneryzacja aplikacji z Dockerem | `M10` | Wieloetapowe `Dockerfile` (non-root) oraz wielousługowy `docker-compose.yml` |
| **12** | Przygotowanie pipeline CI/CD | `M10`, `M11` | Workflowy **GitHub Actions** (build, testy z Testcontainers, skan podatności, GHCR, deploy) |
| **13** | Wdrażanie aplikacji na serwer Linux lub w chmurze | `M10`, `M11` | Wdrożenie na serwer **Linux + Nginx + TLS** oraz wdrożenie w **Azure** (Terraform) |
| **14** | Rozumienie podstaw bezpieczeństwa aplikacji webowych | `M07`, `M10`, `M12` | Ochrona przed OWASP Top 10 (SQLi, XSS, CSRF, SSRF), CORS, Rate Limiting, ochrona PII |
| **15** | Tworzenie dokumentacji technicznej | `M04`, `M12` | Specyfikacja OpenAPI/Scalar, `README.md`, diagramy C4/ERD, ADR, runbook wdrożeniowy |
| **16** | Samodzielne rozwijanie i utrzymywanie większych projektów | `M06`, `M10`, `M12` | Refaktoryzacja, Code Review, migracje zespołowe, testy regresyjne i monitoring |

---

## 3. Diagram Zależności Między Modułami

```mermaid
flowchart TD
    M01["M01: Fundamenty C# 14 i .NET 10 (18h)"] --> M02["M02: OOP, SOLID, Generics, Delegaty i LINQ (24h)"]
    M02 --> M03["M03: Async/Await, DI, Konfiguracja, Logowanie i Architektura (22h)"]
    M03 --> M04["M04: ASP.NET Core — REST API, Minimal APIs, Razor Pages, MVC (28h)"]
    M03 --> M05["M05: Bazy Danych — SQL Server, SSMS, EF Core 10, Dapper, Postgres (30h)"]
    M04 --> M06["M06: Testowanie, Refaktoryzacja, Debugowanie i Profilowanie (22h)"]
    M05 --> M06
    M04 --> M07["M07: Bezpieczeństwo — Identity, JWT, OAuth2/OIDC i OWASP Top 10 (26h)"]
    M05 --> M07
    M06 --> M08["M08: Zadania w Tle, Redis, Polly v8, SignalR i OpenTelemetry (18h)"]
    M07 --> M08
    M04 --> M09["M09: Python jako Uzupełnienie .NET — FastAPI, Pandas, Integracja (22h)"]
    M08 --> M10["M10: DevOps — Docker, Compose, Linux, Nginx i CI/CD (24h)"]
    M09 --> M10
    M10 --> M11["M11: Zaawansowana Infrastruktura — RabbitMQ, Azure, Terraform i K8s (22h)"]
    M11 --> M12["M12: Projekt Końcowy CampaignForge — Finalizacja, Audyt i Obrona (18h)"]
```

---

## 4. Kompletny Spis Treści Kursu (12 Modułów, 73 Lekcje, 274h)

### Podsumowanie Modułów

| Moduł | Nazwa modułu | Lekcje | Szacowany czas | Wymagane wcześniej | Przyrost w **CampaignForge** | Egzamin modułowy |
|:---:|:---|:---:|:---:|:---:|:---|:---|
| **M01** | Fundamenty C# 14 i Platformy .NET 10 | 6 | **18h** | Start | `CampaignForge.Cli` + generator syntetycznych klientów | Test + CLI do parsowania danych bez gotowca + Code Review |
| **M02** | Programowanie Obiektowe, SOLID, Generics, Delegaty i LINQ | 6 | **24h** | M01 | `CampaignForge.Domain` + silnik reguł segmentacji LINQ | Test + system reguł rabatowych/segmentów + Code Review |
| **M03** | Asynchroniczność, DI, Konfiguracja, Logowanie i Architektura | 6 | **22h** | M02 | `CampaignForge.Application` + potok `Channel<T>` + Serilog | Test + wielowątkowy worker importujący + Code Review |
| **M04** | ASP.NET Core — REST API, Minimal APIs, Razor Pages i MVC | 8 | **28h** | M03 | `CampaignForge.Api` (OpenAPI + Scalar) + panel **Razor Pages** | Test + modułowe API z FluentValidation + Code Review |
| **M05** | Bazy Danych — SQL Server, SSMS, EF Core 10, Dapper i PostgreSQL | 8 | **30h** | M03 | `CampaignForge.Infrastructure` + migracje + indeksy + raporty Dapper | Test + projekt bazy, optymalizacja planu w SSMS + Code Review |
| **M06** | Testowanie, Jakość Kodu, Refaktoryzacja, Debugowanie i Profilowanie | 6 | **22h** | M04, M05 | `UnitTests` (xUnit/NSubstitute) + `IntegrationTests` (Testcontainers) | Test + zestaw testów i refaktoryzacja zadanego kodu + Code Review |
| **M07** | Bezpieczeństwo — Identity, JWT, OAuth 2.0/OIDC i OWASP Top 10 | 7 | **26h** | M04, M05 | Identity, JWT + Cookies, Role/Claims, Rate Limiting, ochrona PII | Test + audyt podatności + wdrożenie AuthN/AuthZ + Code Review |
| **M08** | Zadania w Tle, Cache (Redis), Odporność (Polly), SignalR i Obserwowalność | 5 | **18h** | M06, M07 | **Hangfire**, **Redis/HybridCache**, **SignalR** na żywo, **OpenTelemetry** | Test + zadanie cykliczne z cachem i telemetrią + Code Review |
| **M09** | Python jako Uzupełnienie .NET — FastAPI, Pandas i Integracja | 6 | **22h** | M04 | Mikroserwis `python-analytics` (RFM scoring) + integracja Polly v8 | Test + mikroserwis FastAPI z Pytest spięty z .NET + Code Review |
| **M10** | DevOps — Docker, Compose, Linux, Nginx i CI/CD (GitHub Actions) | 6 | **24h** | M08, M09 | `Dockerfile` multi-stage, `docker-compose.yml`, Nginx, CI/CD | Test + konteneryzacja, konfiguracja Nginx i pipeline CI + Code Review |
| **M11** | Zaawansowana Infrastruktura — RabbitMQ, Azure, Terraform i Kubernetes | 5 | **22h** | M10 | Kolejka **RabbitMQ** (Outbox), kod **Terraform**, manifesty **K8s** | Test + kolejka z DLQ i opis infrastruktury w HCL/YAML + Code Review |
| **M12** | Projekt Końcowy „CampaignForge” — Finalizacja, Dokumentacja i Obrona | 4 | **18h** | M11 | Kompletna dokumentacja, seed demo, checklista OWASP, obrona | Obrona projektu portfolio + końcowy przegląd architektoniczny |
| **Σ** | **CAŁY KURS** | **73** | **274h** | — | **Kompletna aplikacja produkcyjna w portfolio** | **12 egzaminów modułowych + 73 mini-weryfikacje** |

---

### Szczegółowa Lista Lekcji (Wszystkie 12 Modułów)

#### Moduł 1: Fundamenty C# 14 i Platformy .NET 10 (Most z C++ i Pythona) — 18h
- **Cel modułu:** Opanowanie narzędzi .NET 10 CLI/SDK, modelu pamięci (CLR, GC vs C++), systemu typów C# 14 oraz pisania czystych aplikacji konsolowych.
- **Technologie:** C# 14, .NET 10 SDK & CLI, NuGet, `System.Text.Json`, `Bogus`.
- **Lekcje:**
  1. `1.1` Architektura .NET 10 LTS, CLR, IL, JIT/AOT oraz .NET CLI (`dotnet`) i NuGet
  2. `1.2` System typów w C# 14 — Value vs Reference Types, `struct`, `record`, `Nullable` (`?`)
  3. `1.3` Składnia C# w porównaniu z C++ i Pythonem — `var`, pattern matching, `Span<T>` i kolekcje podstawowe
  4. `1.4` Kontrola przepływu, obsługa wyjątków (`try-catch-finally`, `IDisposable`/`using`) i wzorzec Result
  5. `1.5` Praca z plikami, strumieniami (`StreamReader`, `System.Text.Json`) i konsolowym I/O
  6. `1.6` Projekt cząstkowy: `CampaignForge.Cli` — walidator i generator syntetycznych rekordów klientów

#### Moduł 2: Programowanie Obiektowe, SOLID, Generics, Delegaty i LINQ — 24h
- **Cel modułu:** Swobodne projektowanie warstwy domenowej zgodnie z OOP i SOLID, bez nadużywania dziedziczenia, z użyciem generyków, zdarzeń i LINQ.
- **Technologie:** C# OOP, SOLID, Generics, Delegates (`Func`/`Action`), Events, LINQ.
- **Lekcje:**
  1. `2.1` OOP w C# — klasy, właściwości (`init`, `required`), enkapsulacja i kompozycja ponad dziedziczeniem
  2. `2.2` Abstrakcja i polimorfizm — Interfaces vs Abstract Classes, Default Interface Methods
  3. `2.3` Zasady SOLID w prawdziwym kodzie biznesowym (refaktoryzacja od problemu do wzorca)
  4. `2.4` Typy generyczne (`Generics`), ograniczenia (`where`), kowariancja i kontrawariancja (`in`/`out`)
  5. `2.5` Delegaty, wyrażenia lambda, `Event` i `EventHandler<T>` w architekturze zdarzeniowej
  6. `2.6` LINQ od podszewki — Deferred vs Immediate Execution, `IEnumerable<T>` vs `IQueryable<T>`, agregacje

#### Moduł 3: Asynchroniczność, DI, Konfiguracja, Logowanie i Architektura — 22h
- **Cel modułu:** Pisanie bezpiecznego kodu asynchronicznego bez deadlocków, zarządzanie zależnościami przez kontener DI, konfiguracją, logami i strukturą projektu.
- **Technologie:** `async`/`await`, `Task`, `CancellationToken`, `Channel<T>`, `Microsoft.Extensions.DependencyInjection`, `IConfiguration`, `ILogger<T>`, Serilog, Mapperly (vs AutoMapper), własny Mediator (vs MediatR).
- **Lekcje:**
  1. `3.1` Asynchroniczność (`async`/`await`), `Task`, `ValueTask` i maszyna stanów (kontrast z Pythonem i C++)
  2. `3.2` Anulowanie i współbieżność — `CancellationToken`, `Task.WhenAll`, `SemaphoreSlim`, `Channel<T>`
  3. `3.3` Dependency Injection — kontener IoC, `Transient`/`Scoped`/`Singleton` i pułapka Captive Dependency
  4. `3.4` Konfiguracja aplikacji (`IConfiguration`, Options Pattern, User Secrets, zmienne środowiskowe)
  5. `3.5` Logowanie strukturalne — `ILogger<T>`, `LoggerMessage` source generator i **Serilog**
  6. `3.6` Architektura aplikacji (.NET Layered, Clean, Vertical Slice) oraz dylematy **Mapperly/AutoMapper** i **MediatR**

#### Moduł 4: ASP.NET Core — REST API, Minimal APIs, Razor Pages, MVC i Walidacja — 28h
- **Cel modułu:** Świadome budowanie API oraz interfejsów webowych SSR w ASP.NET Core i umiejętność wyboru odpowiedniego podejścia do problemu.
- **Technologie:** ASP.NET Core 10, Kestrel, Middleware, REST, HTTP/HTTPS, Controllers, Minimal APIs, DTO, FluentValidation, Filters, `Microsoft.AspNetCore.OpenApi`, `Scalar.AspNetCore`, Razor Pages, ASP.NET Core MVC.
- **Lekcje:**
  1. `4.1` Architektura HTTP/HTTPS, serwer Kestrel i potok żądań (Middleware Pipeline)
  2. `4.2` Projektowanie REST API — zasoby, metody HTTP, kody statusu i `ProblemDetails` (RFC 9457)
  3. `4.3` Controllers Web API — Routing, Model Binding, `ApiController` i Action Results
  4. `4.4` Minimal APIs w .NET 10 — `TypedResults`, `RouteGroupBuilder`, Endpoint Filters
  5. `4.5` DTO, walidacja danych (Data Annotations vs **FluentValidation**) i Filtry ASP.NET Core
  6. `4.6` Dokumentacja kontraktu — natywny **OpenAPI 3.1 + Scalar** (oraz jak czytać starsze konfiguracje Swagger/Swashbuckle)
  7. `4.7` Server-Side Rendering bez ciężkiego JS — **Razor Pages** (PageModel, Tag Helpers, formularze)
  8. `4.8` **ASP.NET Core MVC** i kryteria wyboru architektury webowej (Web API vs Minimal API vs Razor Pages vs MVC)

#### Moduł 5: Bazy Danych — SQL Server, SSMS, EF Core 10, Dapper i PostgreSQL — 30h
- **Cel modułu:** Biegłe łączenie warstwy obiektowej z relacyjną bazą SQL Server, optymalizacja zapytań przy użyciu planów wykonania i migracji produkcyjnych.
- **Technologie:** Microsoft SQL Server, SSMS, T-SQL, EF Core 10, LINQ to Entities, Migrations, Transactions, Indexes, Query Execution Plans, Dapper, PostgreSQL (`Npgsql`).
- **Lekcje:**
  1. `5.1` SQL Server, SSMS i zaawansowany T-SQL (CTEs, funkcje okna, `MERGE`, porównanie z Teradatą)
  2. `5.2` Entity Framework Core 10 — `DbContext`, Fluent API (`IEntityTypeConfiguration<T>`) i relacje
  3. `5.3` Migracje schematu bazy — code-first, migracje zespołowe, skrypty SQL i seedowanie danych
  4. `5.4` LINQ to Entities pod maską — tłumaczenie na SQL, Change Tracker, `AsNoTracking()`, problem N+1
  5. `5.5` Transakcje, poziomy izolacji (Read Committed, Snapshot), współbieżność optymistyczna (`RowVersion`)
  6. `5.6` Wydajność SQL Server — indeksy (Clustered/Non-Clustered/Covering) i analiza Query Execution Plans w SSMS
  7. `5.7` **Dapper** jako micro-ORM — szybkie zapytania raportowe, procedury składowane, hybryda EF Core + Dapper
  8. `5.8` **PostgreSQL** jako alternatywny silnik — różnice wobec T-SQL, typy `jsonb` i obsługa wielobazowości

#### Moduł 6: Testowanie, Jakość Kodu, Refaktoryzacja, Debugowanie i Profilowanie — 22h
- **Cel modułu:** Pisanie rzetelnych testów jednostkowych i integracyjnych na prawdziwym silniku DB, wykrywanie wąskich gardeł oraz prowadzenie profesjonalnego Code Review.
- **Technologie:** xUnit, NSubstitute (i przegląd Moq), `WebApplicationFactory`, Testcontainers (SQL Server), FluentValidation.TestHelper, analizatory Roslyn, `dotnet-counters`, `dotnet-trace`, `BenchmarkDotNet`.
- **Lekcje:**
  1. `6.1` Testy jednostkowe z **xUnit** — wzorzec AAA, `[Fact]`, `[Theory]`, testowanie reguł brzegowych
  2. `6.2` Izolacja zależności — Test Doubles i **NSubstitute** (wraz z rozpoznawaniem składni **Moq**)
  3. `6.3` Testy integracyjne API i baz danych — `WebApplicationFactory` + **Testcontainers** (dlaczego unikamy `EF InMemory`)
  4. `6.4` Testowanie walidatorów, kontraktów API i reguł architektury
  5. `6.5` Refaktoryzacja, Code Review, konwencje `.editorconfig` i analizatory statyczne Roslyn
  6. `6.6` Debugowanie zaawansowane i profilowanie wydajności/pamięci (`dotnet-counters`, `dotnet-trace`, `BenchmarkDotNet`)

#### Moduł 7: Bezpieczeństwo Aplikacji — Identity, JWT, OAuth 2.0/OIDC i OWASP Top 10 — 26h
- **Cel modułu:** Świadome zabezpieczanie aplikacji webowych i API przed najgroźniejszymi podatnościami oraz poprawne projektowanie AuthN/AuthZ.
- **Technologie:** ASP.NET Core Identity, JWT, OAuth 2.0, OpenID Connect, Role & Claims, Password Hashing, User Secrets / Key Vault, OWASP Top 10, Rate Limiting, CORS.
- **Lekcje:**
  1. `7.1` Fundamenty AuthN/AuthZ, bezpieczne hashowanie haseł (`Argon2id`/`PBKDF2`) i Secrets Management
  2. `7.2` **ASP.NET Core Identity** i Cookies Auth — cykl życia sesji, lockout, ochrona konta
  3. `7.3` **JWT** dla REST API — podpisywanie, walidacja tokenów, Refresh Tokens i unieważnianie
  4. `7.4` **Role, Claims i Policy-Based Authorization** — autoryzacja zasobowa (`IAuthorizationHandler`)
  5. `7.5` **OAuth 2.0 i OpenID Connect (OIDC)** — Authorization Code + PKCE, Client Credentials, zewnętrzne IdP
  6. `7.6` **OWASP Top 10 w .NET (cz. 1)** — SQL Injection, XSS/CSP, CSRF, Mass Assignment
  7. `7.7` **OWASP Top 10 w .NET (cz. 2)** — SSRF, CORS, **Rate Limiting**, ochrona danych PII i audyt bezpieczeństwa

#### Moduł 8: Zadania w Tle, Cache (Redis), Odporność (Polly), SignalR i Obserwowalność — 18h
- **Cel modułu:** Rozbudowa systemu o przetwarzanie w tle, wydajny cache rozproszony, odporność na awarie sieciowe, aktualizacje na żywo i telemetrię.
- **Technologie:** `BackgroundService`, Hangfire, Redis, `HybridCache`, Polly v8 (`Microsoft.Extensions.Http.Resilience`), SignalR, OpenTelemetry, Health Checks, przegląd Elasticsearch/OpenSearch.
- **Lekcje:**
  1. `8.1` Zadania w tle — `IHostedService`/`BackgroundService` vs **Hangfire** (cron, kolejki, trwałość)
  2. `8.2` Caching wielopoziomowy — `IMemoryCache`, **Redis** (`IDistributedCache`) i **`HybridCache`**
  3. `8.3` Odporność na awarie — **Polly v8** i `Microsoft.Extensions.Http.Resilience` (Retry, Circuit Breaker, Timeout)
  4. `8.4` Komunikacja w czasie rzeczywistym — **SignalR** (Hubs, grupy i pasek postępu w Razor Pages)
  5. `8.5` Obserwowalność — **OpenTelemetry** (Traces, Metrics, Logs), Health Checks oraz wprowadzenie do **Elasticsearch/OpenSearch**

#### Moduł 9: Python jako Uzupełnienie .NET — FastAPI, Pandas i Integracja — 22h
- **Cel modułu:** Wykorzystanie Pythona tam, gdzie błyszczy (czyszczenie i analiza danych w Pandas, szybkie API analityczne), i bezpieczne spięcie go z aplikacją .NET.
- **Technologie:** Python 3.12+, `venv`/`uv`, `typing`, OOP, Pydantic v2, Pandas, SQLAlchemy 2.0, FastAPI, HTTPX, Pytest.
- **Lekcje:**
  1. `9.1` Profesjonalny Python — `venv`/`uv`, ścisłe typowanie (`typing`, `mypy`/`ruff`) i OOP
  2. `9.2` **Pydantic v2** i **Pandas** — walidacja schematów, czyszczenie masowych plików CSV i scoring RFM
  3. `9.3` **SQLAlchemy 2.0** — mapowanie i bezpieczne zapytania do relacyjnej bazy danych z Pythona
  4. `9.4` **FastAPI** i **HTTPX** — budowa asynchronicznego mikroserwisu analitycznego i dokumentacja OpenAPI
  5. `9.5` Testowanie w **Pytest** — fixtures, mockowanie, testowanie endpointów FastAPI i reguł Pandas
  6. `9.6` Integracja **.NET 10 <-> Python FastAPI** — typowany `HttpClient` + Polly v8, korelacja logów i uwierzytelnianie M2M

#### Moduł 10: DevOps — Docker, Compose, Linux, Nginx i CI/CD (GitHub Actions) — 24h
- **Cel modułu:** Pełna automatyzacja budowania, testowania, pakowania i wdrażania wielousługowej aplikacji na własnym serwerze Linux z HTTPS.
- **Technologie:** Docker, Docker Compose, Linux, SSH, systemd, Nginx, GitHub Actions, GHCR, CI/CD.
- **Lekcje:**
  1. `10.1` Zaawansowany **Docker** dla .NET 10 i Pythona — multi-stage builds, obrazy chiseled/non-root i optymalizacja warstw
  2. `10.2` Orkiestracja w **Docker Compose** — sieci, wolumeny, healthchecks i lokalne środowisko CampaignForge
  3. `10.3` Administracja **Linuxem** pod wdrożenia — SSH (klucze, hardening), `ufw`, uprawnienia, `systemd`, analiza logów
  4. `10.4` **Nginx** jako Reverse Proxy — TLS/HTTPS, nagłówki `X-Forwarded-*`, obsługa WebSocket dla SignalR i kompresja
  5. `10.5` Pipeline **CI w GitHub Actions** — automatyczny build, testy (xUnit + Testcontainers + Pytest), skan podatności i push do GHCR
  6. `10.6` Pipeline **CD w GitHub Actions** — zautomatyzowany deploy na Linuxa przez SSH, sekrety i strategia rollbacku

#### Moduł 11: Zaawansowana Infrastruktura — RabbitMQ, Azure, Terraform i Kubernetes — 22h
*(Odblokowywany dopiero po opanowaniu Dockera, Nginx i podstawowych wdrożeń na Linuxie w Module 10)*
- **Cel modułu:** Zrozumienie asynchronicznej komunikacji przez brokery wiadomości oraz nowoczesnej infrastruktury chmurowej i orkiestracji kontenerów.
- **Technologie:** RabbitMQ, MassTransit (v8 OSS / świadomość v9), Microsoft Azure, Terraform, Kubernetes.
- **Lekcje:**
  1. `11.1` **RabbitMQ** od podstaw — Exchanges, Queues, Dead Letter Queues (DLQ) i wzorzec Transactional Outbox
  2. `11.2` Abstrakcja z **MassTransit** — konsumenci, retry policies, Sagi oraz analiza licencji v8 vs v9
  3. `11.3` Chmura **Microsoft Azure** dla .NET — Container Apps, Azure SQL, Key Vault, Managed Identity i App Insights
  4. `11.4` Infrastructure as Code z **Terraform** — deklarowanie infrastruktury Azure w HCL, zmienne i zarządzanie stanem
  5. `11.5` Wprowadzenie do **Kubernetes** — Pody, Deploymenty, Services, Probes, Secrets i kryteria kiedy warto stosować K8s

#### Moduł 12: Projekt Końcowy „CampaignForge” — Finalizacja, Dokumentacja i Obrona — 18h
- **Cel modułu:** Domknięcie kompletnego projektu klasy komercyjnej, przeprowadzenie audytu bezpieczeństwa i przygotowanie repozytorium pod rekrutację Junior .NET Developera.
- **Technologie:** Wszystkie technologie kursu, ADR, Mermaid/C4, checklista OWASP, `dotnet list package --vulnerable`.
- **Etapy (Lekcje):**
  1. `12.1` Finalizacja integracji end-to-end i przygotowanie generatora danych demonstracyjnych (100% syntetycznych)
  2. `12.2` Profesjonalna dokumentacja techniczna (`README.md`, instrukcja 1-komendowa, diagramy architektury i ERD, ADR)
  3. `12.3` Audyt jakości, wydajności i bezpieczeństwa (checklista OWASP, skan podatności, walidacja logów i pokrycia testami)
  4. `12.4` Egzamin końcowy i symulacja technicznej obrony projektu (Code Review + pytania architektoniczne)

---

## 5. Klasyfikacja Technologii — Obowiązkowe, Zalecane i Opcjonalne

Pełna analiza każdej z technologii (w tym wszystkich 14 pozycji z Sekcji 4 wymagań oraz zmian licencyjnych 2025/2026) znajduje się w dokumencie [`docs/02-MATRYCA-TECHNOLOGII-2026.md`](docs/02-MATRYCA-TECHNOLOGII-2026.md). Poniżej skrócone zestawienie priorytetów dla Junior .NET Developera:

| Poziom | Zakres technologii | Dlaczego ta kategoria? |
|:---|:---|:---|
| **OBOWIĄZKOWE** *(Must-Have Juniora)* | **C# 14**, **.NET 10 SDK/CLI**, OOP, SOLID, Generics, LINQ, Exceptions, `async`/`await`, `CancellationToken`, DI, Options Pattern, `ILogger<T>`, NuGet; **ASP.NET Core Web API** (Controllers & Minimal APIs), REST, HTTP/HTTPS, Routing, Middleware, Model Binding, DTO, OpenAPI (`Microsoft.AspNetCore.OpenApi` + `Scalar` / czytanie Swaggera); **SQL Server**, SSMS, T-SQL, **EF Core 10**, Migrations, Relacje, Transakcje, Indeksy, Plany Zapytań; **xUnit**, Mocking (**NSubstitute**/Moq), Testy integracyjne (`WebApplicationFactory` + Testcontainers), Refactoring, Debugging; **Identity**, AuthN/AuthZ, **JWT**, Role & Claims, Password Hashing, Secrets Management, **OWASP Top 10** (SQLi, XSS, CSRF, SSRF, CORS); **Git & GitHub**, **Docker**, **Docker Compose**, podstawy **Linux & SSH**, **GitHub Actions CI/CD**; podstawy **Python** (`venv`, `typing`, `Requests`/`HTTPX`, `FastAPI`, `Pydantic`, `Pytest`). | Bezpośrednie wymagania techniczne na stanowiska Junior .NET Developer i codzienna baza w projektach komercyjnych. |
| **ZALECANE** *(Przewaga Rynkowa)* | Delegates & Events, **Razor Pages** & **ASP.NET Core MVC** (SSR bez JS), **FluentValidation**, **Serilog**, **Dapper**, **PostgreSQL**, **OAuth 2.0 / OIDC**, **Rate Limiting**, **Nginx** (Reverse Proxy + TLS), **Polly v8** (`Microsoft.Extensions.Http.Resilience`), **Redis** (`HybridCache`), **Hangfire** / `BackgroundService`, **Pandas** & **SQLAlchemy** (dla warstwy danych w Pythonie), podstawy **Azure** (App Service/Container Apps, Key Vault), **OpenTelemetry**. | Oddzielają kandydata po prostych tutorialach od inżyniera gotowego do pracy w prawdziwym zespole produkcyjnym. |
| **OPCJONALNE / ZAAWANSOWANE** *(Horyzont Mid / Rozszerzenia)* | **RabbitMQ**, **MassTransit** (z uwagą o licencji v9 vs v8 OSS), **SignalR**, **Terraform**, **Kubernetes**, **Elasticsearch / OpenSearch**, **MediatR** (uwaga na licencję v13+ -> uczymy też własnego dispatchera), **AutoMapper** (uwaga na licencję v15+ -> uczymy **Mapperly** i mapowania jawnego), zaawansowane profilowanie (`BenchmarkDotNet`, `dotnet-trace`). | Świadome wprowadzenie dopiero po opanowaniu fundamentów — uczymy *jakiego problemu* dotykają i kiedy ich **nie** używać (unikanie overengineeringu). |

---

## 6. Harmonogram Nauki dla Osoby Studiującej i Pracującej

> [!TIP]
> Szczegółowy harmonogram tydzień po tygodniu oraz interaktywna lista kontrolna postępów znajdują się w [`docs/03-HARMONOGRAM-NAUKI.md`](docs/03-HARMONOGRAM-NAUKI.md).

Dla osoby łączącej **pracę zawodową i studia** jedynym skutecznym podejściem jest powtarzalny rytm z wbudowanym zapasem na sesję egzaminacyjną:

- **Rekomendowany rytm (Tryb Standardowy): 8–10 godzin tygodniowo**
  - **2 wieczory w tygodniu roboczym (np. wtorek i czwartek, po 2h):** Teoria + analiza kodu + wykonanie ćwiczeń jednej lekcji.
  - **1 blok weekendowy (sobota lub niedziela, 4–5h):** Kolejna lekcja, rozbudowa projektu `CampaignForge` lub egzamin modułowy + Code Review.
- **Czas trwania całego programu:**
  - `274h` materiału ÷ `~9h/tydz.` = **30 tygodni pracy merytorycznej**.
  - **+ 4 tygodnie buforowe** (1 tydzień buforu co 7–8 tygodni na sesję na uczelni, projekty semestralne, nadgodziny lub odpoczynek).
  - **Łącznie: ~34 tygodnie (ok. 8 miesięcy)** do pełnej gotowości portfolio i egzaminu końcowego.
- **Alternatywnie (Tryb Intensywny / Okres wakacyjny — 14–15h/tydz.):** ok. **19–20 tygodni**.

---

## 7. Projekt Końcowy „CampaignForge” (Portfolio GitHub)

W trakcie całego kursu budujemy przyrostowo jeden spójny system klasy produkcyjnej:

**CampaignForge — System Zarządzania Kampaniami Marketingowymi i Segmentacją Klientów**

- **Dane w 100% syntetyczne:** Generowane automatycznie biblioteką `Bogus` (.NET) oraz `Faker`/`Pandas` (Python). Brak jakiegokolwiek powiązania z realnymi danymi firmowymi.
- **Kluczowe komponenty i możliwości:**
  - Zarządzanie bazą klientów, kanałami kontaktu i zgodami marketingowymi (RODO/consent audit).
  - Dynamiczne reguły segmentacji klientów + cykliczne przeliczanie przez **Hangfire** i mikroserwis **Python FastAPI + Pandas** (scoring RFM).
  - Planowanie, walidacja i symulacja kampanii z aktualizacją statusów na żywo w panelu **Razor Pages** przez **SignalR**.
  - Bezpieczny dostęp: **ASP.NET Core Identity + JWT + Role/Claims + Rate Limiting + Audit Log**.
  - Pełna obserwowalność (**Serilog + OpenTelemetry**), odporność (**Polly v8 + Redis HybridCache**), testy (**xUnit + NSubstitute + Testcontainers + Pytest**), **Docker Compose + Nginx + GitHub Actions CI/CD**, a w Module 11 także **RabbitMQ**, **Terraform** i **Azure**.

Pełna architektura, diagramy Mermaid (architektura i ERD) oraz plan przyrostu dla każdego modułu znajdują się w [`docs/04-PROJEKT-KONCOWY-SPEC.md`](docs/04-PROJEKT-KONCOWY-SPEC.md).

---

## 8. Nawigacja po Dokumentacji Kursu

| Plik / Katalog | Zawartość |
|:---|:---|
| [`docs/01-SYLABUS-SZCZEGOLOWY.md`](docs/01-SYLABUS-SZCZEGOLOWY.md) | Rozbudowany opis każdego z 12 modułów, wszystkich 73 lekcji, wymagań, przyrostów projektu i egzaminów |
| [`docs/02-MATRYCA-TECHNOLOGII-2026.md`](docs/02-MATRYCA-TECHNOLOGII-2026.md) | Pełna klasyfikacja technologii, analiza licencyjna 2025/2026 oraz porównanie podejść ASP.NET Core |
| [`docs/03-HARMONOGRAM-NAUKI.md`](docs/03-HARMONOGRAM-NAUKI.md) | Harmonogram tydzień po tygodniu (Tryb Standardowy i Intensywny) + tracker postępów `[ ]` |
| [`docs/04-PROJEKT-KONCOWY-SPEC.md`](docs/04-PROJEKT-KONCOWY-SPEC.md) | Specyfikacja architektoniczna **CampaignForge**, diagramy Mermaid, ERD, ewolucja M01–M12 |
| [`docs/05-METODYKA-I-ZASADY-OCENIANIA.md`](docs/05-METODYKA-I-ZASADY-OCENIANIA.md) | Struktura 12 sekcji lekcji, rubryka Code Review i 5-krokowy protokół korygowania błędów |
| [`templates/SZABLON-LEKCJI.md`](templates/SZABLON-LEKCJI.md) | Szablon pojedynczej lekcji (wszystkie 12 wymaganych sekcji + weryfikacja wiedzy) |
| [`templates/SZABLON-EGZAMINU-MODULOWEGO.md`](templates/SZABLON-EGZAMINU-MODULOWEGO.md) | Szablon egzaminu kończącego moduł i raportu Code Review |
| [`modules/`](modules/) | Katalogi `M01`–`M12` na lekcje, ćwiczenia i rozwiązania egzaminów |
| [`project/`](project/) | Katalog docelowy na kod źródłowy rozwijanego projektu portfolio **CampaignForge** |

---

> **Następny krok:** Po zapoznaniu się z powyższym planem potwierdź jego akceptację (lub wskaż ewentualne zmiany w zakresie lub harmonogramie), a uruchomimy interaktywnie **Moduł 1 — Lekcję 1.1**.
