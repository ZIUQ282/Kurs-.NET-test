# Realistyczny Harmonogram Nauki i Tracker Postępów

Kurs obejmuje **12 modułów (73 lekcje, łącznie ok. 274 godzin)** zaprojektowanych z myślą o osobie **łączącej studia wyższe oraz pracę zawodową**. Kluczem do ukończenia tak dużego programu nie jest jednorazowy zryw po 6 godzin dziennie, lecz powtarzalny rytm tygodniowy i zaplanowane tygodnie buforowe.

---

## 1. Dwa Warianty Tempa Nauki

### Wariant A: Tryb Standardowy (Rekomendowany na rok akademicki i pracę)
- **Nakład czasu:** **8–10 godzin tygodniowo** (~9h średnio).
- **Czas trwania:** **30 tygodni pracy merytorycznej + 4 tygodnie buforowe = 34 tygodnie (~8 miesięcy)**.
- **Przykładowy rozkład tygodnia:**
  - **Wtorek (19:00–21:00 — 2h):** Teoria + analiza kodu jednej lekcji + quiz kontrolny.
  - **Czwartek (19:00–21:00 — 2h):** Ćwiczenia praktyczne + zadawanie pytań instruktorowi.
  - **Sobota lub Niedziela (4–5h ciągłego bloku):** Kolejna lekcja lub przyrost projektu **CampaignForge** albo egzamin modułowy z Code Review.
- **Tygodnie buforowe (T8, T16, T24, T31):** Przeznaczone na sesję egzaminacyjną na uczelni, pilne wdrożenia w pracy, nadrobienie zaległości lub odpoczynek — bez poczucia winy i porzucenia kursu.

### Wariant B: Tryb Intensywny (Okres wakacyjny / mniejsze obciążenie na studiach)
- **Nakład czasu:** **14–15 godzin tygodniowo**.
- **Czas trwania:** **19–20 tygodni (~4,5–5 miesięcy)** (w tym 1 tydzień buforowy po połowie kursu).
- **Rozkład tygodnia:** 3 wieczory po 2,5h + 1 blok weekendowy 6–7h.

---

## 2. Mapa Tydzień po Tygodniu (Tryb Standardowy — 34 Tygodnie)

| Tydzień | Moduł | Zakres pracy | Cel na koniec tygodnia | Szac. czas |
|:---:|:---:|:---|:---|:---:|
| **T01** | `M01` | Lekcje `1.1`, `1.2`, `1.3` | Środowisko .NET 10 SDK, typy wartościowe/referencyjne, pattern matching | 9h |
| **T02** | `M01` | Lekcje `1.4`, `1.5`, `1.6` + **Egzamin M01** | Wyjątki, `IDisposable`, I/O + działające `CampaignForge.Cli` + zaliczony M01 | 9h |
| **T03** | `M02` | Lekcje `2.1`, `2.2`, `2.3` | Czyste OOP, interfejsy vs klasy abstrakcyjne, SOLID w domenie | 9h |
| **T04** | `M02` | Lekcje `2.4`, `2.5` | Generics, wariancja, delegaty i zdarzenia domenowe | 8h |
| **T05** | `M02` | Lekcja `2.6` + projekt M02 + **Egzamin M02** | Biegły LINQ, silnik reguł segmentacji w `Domain` + zaliczony M02 | 7h |
| **T06** | `M03` | Lekcje `3.1`, `3.2`, `3.3` | `async/await`, `CancellationToken`, `Channel<T>`, cykle życia DI | 9h |
| **T07** | `M03` | Lekcje `3.4`, `3.5`, `3.6` | Options Pattern, Serilog, warstwy architektury, Mapperly vs AutoMapper | 9h |
| **T08** | `BUFOR` | **Bufor #1** + **Egzamin M03** (4h) | Dokończenie potoku `Channel<T>` w `Application`, Code Review M03 + oddech | 4h (+bufor) |
| **T09** | `M04` | Lekcje `4.1`, `4.2`, `4.3` | Middleware, REST API, `ProblemDetails`, Controllers Web API | 10h |
| **T10** | `M04` | Lekcje `4.4`, `4.5`, `4.6` | Minimal APIs (`TypedResults`), `FluentValidation`, OpenAPI 3.1 + Scalar | 10h |
| **T11** | `M04` | Lekcje `4.7`, `4.8` + **Egzamin M04** | Panel SSR w **Razor Pages**, porównanie MVC + zaliczony M04 | 8h |
| **T12** | `M05` | Lekcje `5.1`, `5.2`, `5.3` | SQL Server / SSMS (T-SQL), `DbContext` Fluent API, migracje i seed `Bogus` | 10h |
| **T13** | `M05` | Lekcje `5.4`, `5.5`, `5.6` | LINQ to Entities (N+1), transakcje, `RowVersion`, indeksy i Execution Plans | 10h |
| **T14** | `M05` | Lekcje `5.7`, `5.8` + **Egzamin M05** | Hybryda EF Core + **Dapper**, konfiguracja **PostgreSQL** + zaliczony M05 | 10h |
| **T15** | `M06` | Lekcje `6.1`, `6.2`, `6.3` | **xUnit**, **NSubstitute**, testy integracyjne `WebApplicationFactory` + **Testcontainers** | 10h |
| **T16** | `BUFOR` | **Bufor #2** (Sesja / Regeneracja) | Zapas na uczelnię/pracę + utrwalenie testów SQL z M06 | — |
| **T17** | `M06` | Lekcje `6.4`, `6.5`, `6.6` + **Egzamin M06** | Testowanie walidatorów, Code Review, `.editorconfig`, `dotnet-counters` + zaliczony M06 | 12h |
| **T18** | `M07` | Lekcje `7.1`, `7.2`, `7.3` | Hashing, Secrets Management, ASP.NET Core Identity, Cookies, JWT + Refresh Tokens | 10h |
| **T19** | `M07` | Lekcje `7.4`, `7.5`, `7.6` | Role/Claims/Policies, IDOR protection, OAuth 2.0/OIDC, SQLi, XSS, CSRF | 10h |
| **T20** | `M07` | Lekcja `7.7` + projekt M07 + **Egzamin M07** | SSRF, CORS, Rate Limiting, ochrona PII + audyt bezpieczeństwa + zaliczony M07 | 6h |
| **T21** | `M08` | Lekcje `8.1`, `8.2`, `8.3` | `BackgroundService` vs **Hangfire**, **Redis + HybridCache**, **Polly v8** | 10h |
| **T22** | `M08` | Lekcje `8.4`, `8.5` + **Egzamin M08** | **SignalR** na żywo w Razor Pages, **OpenTelemetry**, Health Checks + zaliczony M08 | 8h |
| **T23** | `M09` | Lekcje `9.1`, `9.2`, `9.3` | Python `venv`/`typing`, **Pydantic v2**, **Pandas** (scoring RFM), SQLAlchemy 2.0 | 10h |
| **T24** | `BUFOR` | **Bufor #3** | Zapas na egzaminy / powtórka Pandas & FastAPI | — |
| **T25** | `M09` | Lekcje `9.4`, `9.5`, `9.6` + **Egzamin M09** | **FastAPI + HTTPX**, testy **Pytest**, integracja `.NET <-> Python` + zaliczony M09 | 12h |
| **T26** | `M10` | Lekcje `10.1`, `10.2`, `10.3` | Multi-stage `Dockerfile`, `docker-compose.yml`, hardening Linuxa i SSH | 10h |
| **T27** | `M10` | Lekcje `10.4`, `10.5` | **Nginx** (TLS + ForwardedHeaders + WebSockets), **GitHub Actions CI** + GHCR | 9h |
| **T28** | `M10` | Lekcja `10.6` + projekt M10 + **Egzamin M10** | Automatyczny deploy CD na Linuxa, rollback + zaliczony M10 | 5h |
| **T29** | `M11` | Lekcje `11.1`, `11.2`, `11.3` | **RabbitMQ** + Outbox, MassTransit v8 (vs v9), **Azure** (Container Apps, Key Vault) | 11h |
| **T30** | `M11` | Lekcje `11.4`, `11.5` + **Egzamin M11** | **Terraform** (HCL dla Azure), wprowadzenie do **Kubernetes** + zaliczony M11 | 11h |
| **T31** | `BUFOR` | **Bufor #4** | Wyrównanie zaległości i przygotowanie końcowego sprintu portfolio | — |
| **T32** | `M12` | Etapy `12.1`, `12.2` | Spięcie E2E, generator danych demo, `README.md`, diagramy C4/ERD i ADR | 10h |
| **T33** | `M12` | Etap `12.3` | Kompleksowy audyt OWASP, skan podatności, testy i optymalizacja | 4h |
| **T34** | `M12` | Etap `12.4` (**Egzamin końcowy i Obrona**) | Symulacja technicznej rozmowy Junior .NET Developer i publikacja portfolio! | 4h |

---

## 3. Jak Maksymalnie Wykorzystać Czas Nauki?

1. **Zasada 30/70:** Maksymalnie 30% czasu przeznaczaj na czytanie teorii, a minimum 70% na pisanie kodu, eksperymentowanie w debuggerze i łamanie własnych założeń.
2. **Oficjalne źródła ponad losowe blogi:** Korzystaj z `learn.microsoft.com` (zawsze sprawdzaj selektor wersji w lewym górnym rogu: ustawiony na **.NET 10**).
3. **Własne notatki ADR:** Dla każdej ważnej decyzji w `CampaignForge` zapisuj 3–5 zdań: *Dlaczego wybraliśmy X zamiast Y?* — to gotowe odpowiedzi na pytania rekrutacyjne.
4. **Nigdy nie odkładaj Code Review:** Jeśli masz tylko 45 minut w tygodniu, zrób 1 mały, dobrze przemyślany commit zamiast pisać na szybko kod, którego nie rozumiesz.

---

## 4. Interaktywny Tracker Postępów (12 Modułów, 73 Lekcje, 12 Egzaminów)

### Moduł 1 — Fundamenty C# 14 i Platformy .NET 10 (18h)
- [ ] `1.1` Architektura .NET 10 LTS, CLR, IL, JIT/AOT oraz .NET CLI (`dotnet`) i NuGet
- [ ] `1.2` System typów w C# 14 — Value vs Reference Types, `struct`, `record`, `Nullable` (`?`)
- [ ] `1.3` Składnia C# w porównaniu z C++ i Pythonem — `var`, pattern matching, `Span<T>` i kolekcje podstawowe
- [ ] `1.4` Kontrola przepływu, obsługa wyjątków (`try-catch-finally`, `IDisposable`/`using`) i wzorzec Result
- [ ] `1.5` Praca z plikami, strumieniami (`StreamReader`, `System.Text.Json`) i konsolowym I/O
- [ ] `1.6` Projekt cząstkowy: `CampaignForge.Cli` — walidator i generator syntetycznych rekordów klientów
- [ ] **Egzamin Modułu 1 + Code Review**

### Moduł 2 — Programowanie Obiektowe, SOLID, Generics, Delegaty i LINQ (24h)
- [ ] `2.1` OOP w C# — klasy, właściwości (`init`, `required`), enkapsulacja i kompozycja ponad dziedziczeniem
- [ ] `2.2` Abstrakcja i polimorfizm — Interfaces vs Abstract Classes, Default Interface Methods
- [ ] `2.3` Zasady SOLID w prawdziwym kodzie biznesowym (refaktoryzacja od problemu do wzorca)
- [ ] `2.4` Typy generyczne (`Generics`), ograniczenia (`where`), kowariancja i kontrawariancja (`in`/`out`)
- [ ] `2.5` Delegaty, wyrażenia lambda, `Event` i `EventHandler<T>` w architekturze zdarzeniowej
- [ ] `2.6` LINQ od podszewki — Deferred vs Immediate Execution, `IEnumerable<T>` vs `IQueryable<T>`, agregacje
- [ ] **Egzamin Modułu 2 + Code Review**

### Moduł 3 — Asynchroniczność, DI, Konfiguracja, Logowanie i Architektura (22h)
- [ ] `3.1` Asynchroniczność (`async`/`await`), `Task`, `ValueTask` i maszyna stanów (kontrast z Pythonem i C++)
- [ ] `3.2` Anulowanie i współbieżność — `CancellationToken`, `Task.WhenAll`, `SemaphoreSlim`, `Channel<T>`
- [ ] `3.3` Dependency Injection — kontener IoC, `Transient`/`Scoped`/`Singleton` i pułapka Captive Dependency
- [ ] `3.4` Konfiguracja aplikacji (`IConfiguration`, Options Pattern, User Secrets, zmienne środowiskowe)
- [ ] `3.5` Logowanie strukturalne — `ILogger<T>`, `LoggerMessage` source generator i **Serilog**
- [ ] `3.6` Architektura aplikacji (.NET Layered, Clean, Vertical Slice) oraz dylematy **Mapperly/AutoMapper** i **MediatR**
- [ ] **Egzamin Modułu 3 + Code Review**

### Moduł 4 — ASP.NET Core: REST API, Minimal APIs, Razor Pages i MVC (28h)
- [ ] `4.1` Architektura HTTP/HTTPS, serwer Kestrel i potok żądań (Middleware Pipeline)
- [ ] `4.2` Projektowanie REST API — zasoby, metody HTTP, kody statusu i `ProblemDetails` (RFC 9457)
- [ ] `4.3` Controllers Web API — Routing, Model Binding, `ApiController` i Action Results
- [ ] `4.4` Minimal APIs w .NET 10 — `TypedResults`, `RouteGroupBuilder`, Endpoint Filters
- [ ] `4.5` DTO, walidacja danych (Data Annotations vs **FluentValidation**) i Filtry ASP.NET Core
- [ ] `4.6` Dokumentacja kontraktu — natywny **OpenAPI 3.1 + Scalar** (oraz jak czytać starsze konfiguracje Swagger/Swashbuckle)
- [ ] `4.7` Server-Side Rendering bez ciężkiego JS — **Razor Pages** (PageModel, Tag Helpers, formularze)
- [ ] `4.8` **ASP.NET Core MVC** i kryteria wyboru architektury webowej (Web API vs Minimal API vs Razor Pages vs MVC)
- [ ] **Egzamin Modułu 4 + Code Review**

### Moduł 5 — Bazy Danych: SQL Server, SSMS, EF Core 10, Dapper i PostgreSQL (30h)
- [ ] `5.1` SQL Server, SSMS i zaawansowany T-SQL (CTEs, funkcje okna, `MERGE`, porównanie z Teradatą)
- [ ] `5.2` Entity Framework Core 10 — `DbContext`, Fluent API (`IEntityTypeConfiguration<T>`) i relacje
- [ ] `5.3` Migracje schematu bazy — code-first, migracje zespołowe, skrypty SQL i seedowanie danych
- [ ] `5.4` LINQ to Entities pod maską — tłumaczenie na SQL, Change Tracker, `AsNoTracking()`, problem N+1
- [ ] `5.5` Transakcje, poziomy izolacji (Read Committed, Snapshot), współbieżność optymistyczna (`RowVersion`)
- [ ] `5.6` Wydajność SQL Server — indeksy (Clustered/Non-Clustered/Covering) i analiza Query Execution Plans w SSMS
- [ ] `5.7` **Dapper** jako micro-ORM — szybkie zapytania raportowe, procedury składowane, hybryda EF Core + Dapper
- [ ] `5.8` **PostgreSQL** jako alternatywny silnik — różnice wobec T-SQL, typy `jsonb` i obsługa wielobazowości
- [ ] **Egzamin Modułu 5 + Code Review**

### Moduł 6 — Testowanie, Jakość Kodu, Refaktoryzacja, Debugowanie i Profilowanie (22h)
- [ ] `6.1` Testy jednostkowe z **xUnit** — wzorzec AAA, `[Fact]`, `[Theory]`, testowanie reguł brzegowych
- [ ] `6.2` Izolacja zależności — Test Doubles i **NSubstitute** (wraz z rozpoznawaniem składni **Moq**)
- [ ] `6.3` Testy integracyjne API i baz danych — `WebApplicationFactory` + **Testcontainers** (dlaczego unikamy `EF InMemory`)
- [ ] `6.4` Testowanie walidatorów, kontraktów API i reguł architektury
- [ ] `6.5` Refaktoryzacja, Code Review, konwencje `.editorconfig` i analizatory statyczne Roslyn
- [ ] `6.6` Debugowanie zaawansowane i profilowanie wydajności/pamięci (`dotnet-counters`, `dotnet-trace`, `BenchmarkDotNet`)
- [ ] **Egzamin Modułu 6 + Code Review**

### Moduł 7 — Bezpieczeństwo Aplikacji: Identity, JWT, OAuth 2.0/OIDC i OWASP Top 10 (26h)
- [ ] `7.1` Fundamenty AuthN/AuthZ, bezpieczne hashowanie haseł (`Argon2id`/`PBKDF2`) i Secrets Management
- [ ] `7.2` **ASP.NET Core Identity** i Cookies Auth — cykl życia sesji, lockout, ochrona konta
- [ ] `7.3` **JWT** dla REST API — podpisywanie, walidacja tokenów, Refresh Tokens i unieważnianie
- [ ] `7.4` **Role, Claims i Policy-Based Authorization** — autoryzacja zasobowa (`IAuthorizationHandler`)
- [ ] `7.5` **OAuth 2.0 i OpenID Connect (OIDC)** — Authorization Code + PKCE, Client Credentials, zewnętrzne IdP
- [ ] `7.6` **OWASP Top 10 w .NET (cz. 1)** — SQL Injection, XSS/CSP, CSRF, Mass Assignment
- [ ] `7.7` **OWASP Top 10 w .NET (cz. 2)** — SSRF, CORS, **Rate Limiting**, ochrona danych PII i audyt bezpieczeństwa
- [ ] **Egzamin Modułu 7 + Code Review**

### Moduł 8 — Zadania w Tle, Cache (Redis), Odporność (Polly), SignalR i Obserwowalność (18h)
- [ ] `8.1` Zadania w tle — `IHostedService`/`BackgroundService` vs **Hangfire** (cron, kolejki, trwałość)
- [ ] `8.2` Caching wielopoziomowy — `IMemoryCache`, **Redis** (`IDistributedCache`) i **`HybridCache`**
- [ ] `8.3` Odporność na awarie — **Polly v8** i `Microsoft.Extensions.Http.Resilience` (Retry, Circuit Breaker, Timeout)
- [ ] `8.4` Komunikacja w czasie rzeczywistym — **SignalR** (Hubs, grupy i pasek postępu w Razor Pages)
- [ ] `8.5` Obserwowalność — **OpenTelemetry** (Traces, Metrics, Logs), Health Checks oraz wprowadzenie do **Elasticsearch/OpenSearch**
- [ ] **Egzamin Modułu 8 + Code Review**

### Moduł 9 — Python jako Uzupełnienie .NET: FastAPI, Pandas i Integracja (22h)
- [ ] `9.1` Profesjonalny Python — `venv`/`uv`, ścisłe typowanie (`typing`, `mypy`/`ruff`) i OOP
- [ ] `9.2` **Pydantic v2** i **Pandas** — walidacja schematów, czyszczenie masowych plików CSV i scoring RFM
- [ ] `9.3` **SQLAlchemy 2.0** — mapowanie i bezpieczne zapytania do relacyjnej bazy danych z Pythona
- [ ] `9.4` **FastAPI** i **HTTPX** — budowa asynchronicznego mikroserwisu analitycznego i dokumentacja OpenAPI
- [ ] `9.5` Testowanie w **Pytest** — fixtures, mockowanie, testowanie endpointów FastAPI i reguł Pandas
- [ ] `9.6` Integracja **.NET 10 <-> Python FastAPI** — typowany `HttpClient` + Polly v8, korelacja logów i uwierzytelnianie M2M
- [ ] **Egzamin Modułu 9 + Code Review**

### Moduł 10 — DevOps: Docker, Compose, Linux, Nginx i CI/CD (24h)
- [ ] `10.1` Zaawansowany **Docker** dla .NET 10 i Pythona — multi-stage builds, obrazy chiseled/non-root i optymalizacja warstw
- [ ] `10.2` Orkiestracja w **Docker Compose** — sieci, wolumeny, healthchecks i lokalne środowisko CampaignForge
- [ ] `10.3` Administracja **Linuxem** pod wdrożenia — SSH (klucze, hardening), `ufw`, uprawnienia, `systemd`, analiza logów
- [ ] `10.4` **Nginx** jako Reverse Proxy — TLS/HTTPS, nagłówki `X-Forwarded-*`, obsługa WebSocket dla SignalR i kompresja
- [ ] `10.5` Pipeline **CI w GitHub Actions** — automatyczny build, testy (xUnit + Testcontainers + Pytest), skan podatności i push do GHCR
- [ ] `10.6` Pipeline **CD w GitHub Actions** — zautomatyzowany deploy na Linuxa przez SSH, sekrety i strategia rollbacku
- [ ] **Egzamin Modułu 10 + Code Review**

### Moduł 11 — Zaawansowana Infrastruktura: RabbitMQ, Azure, Terraform i Kubernetes (22h)
- [ ] `11.1` **RabbitMQ** od podstaw — Exchanges, Queues, Dead Letter Queues (DLQ) i wzorzec Transactional Outbox
- [ ] `11.2` Abstrakcja z **MassTransit** — konsumenci, retry policies, Sagi oraz analiza licencji v8 vs v9
- [ ] `11.3` Chmura **Microsoft Azure** dla .NET — Container Apps, Azure SQL, Key Vault, Managed Identity i App Insights
- [ ] `11.4` Infrastructure as Code z **Terraform** — deklarowanie infrastruktury Azure w HCL, zmienne i zarządzanie stanem
- [ ] `11.5` Wprowadzenie do **Kubernetes** — Pody, Deploymenty, Services, Probes, Secrets i kryteria kiedy warto stosować K8s
- [ ] **Egzamin Modułu 11 + Code Review**

### Moduł 12 — Projekt Końcowy „CampaignForge”: Finalizacja, Dokumentacja i Obrona (18h)
- [ ] `12.1` Finalizacja integracji end-to-end i przygotowanie generatora danych demonstracyjnych (100% syntetycznych)
- [ ] `12.2` Profesjonalna dokumentacja techniczna (`README.md`, instrukcja 1-komendowa, diagramy architektury i ERD, ADR)
- [ ] `12.3` Audyt jakości, wydajności i bezpieczeństwa (checklista OWASP, skan podatności, walidacja logów i pokrycia testami)
- [ ] `12.4` Egzamin końcowy i symulacja technicznej obrony projektu (Code Review + pytania architektoniczne)
