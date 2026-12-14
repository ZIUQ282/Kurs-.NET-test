# Specyfikacja Projektu Końcowego „CampaignForge” (Portfolio GitHub)

**CampaignForge** to kompleksowy system klasy produkcyjnej do **zarządzania kampaniami marketingowymi, segmentacją klientów oraz analityką RFM**, budowany przyrostowo od **Modułu 1 aż do Modułu 12**.

> [!CAUTION]
> **Bezwzględna zasada danych syntetycznych:**  
> Wszystkie rekordy klientów, adresy e-mail, zgody i transakcje w projekcie **CampaignForge** są w 100% sztuczne — generowane deterministycznie przez bibliotekę **`Bogus`** (.NET) oraz **`Faker` / `Pandas`** (Python). W repozytorium ani bazach testowych **nigdy nie używamy jakichkolwiek danych z Twojej pracy zawodowej**.

---

## 1. Domeny Funkcjonalne Systemu

1. **Klienci i Zgody Marketingowe (Customer & Consent Management):**
   - Kartoteki syntetycznych klientów z profilami demograficznymi, kanałami kontaktu (e-mail, SMS, push) oraz pełną historią zgód RODO (opt-in / opt-out).
   - Masowy import plików CSV/JSON z walidacją schematu, raportowaniem odrzuconych wierszy i ochroną przed duplikatami.
2. **Segmentacja Klientów i Scoring RFM:**
   - Dynamiczny silnik reguł w C# (np. *klienci z województwa X, ze zgodą E-mail, wartością zakupów > 500 PLN w ostatnich 90 dniach*).
   - Zaawansowany scoring **RFM (Recency, Frequency, Monetary)** wykonywany przez mikroserwis **Python FastAPI + Pandas**.
3. **Zarządzanie Kampaniami i Harmonogramem Wysyłek:**
   - Maszyna stanów kampanii (`Draft -> Scheduled -> Running -> Completed / Cancelled / Failed`) z ochroną niezmienników w domenie.
   - Zlecanie i ponawianie wykonania kampanii w tle za pomocą **Hangfire**, z aktualizacją postępu na żywo w UI przez **SignalR**.
4. **Bezpieczeństwo, Role i Audyt:**
   - Konta użytkowników w **ASP.NET Core Identity**, role (`Admin`, `CampaignManager`, `Analyst`, `Viewer`), hybrydowe uwierzytelnianie (Cookies dla panelu Razor Pages + JWT z Refresh Tokenami dla REST API), polityki zasobowe, **Rate Limiting** i nieedytowalny dziennik zdarzeń (`AuditLogs`).
5. **Panel Operacyjny SSR + REST API:**
   - Udokumentowane REST API w **ASP.NET Core 10** (**OpenAPI 3.1 + Scalar**).
   - Lekki, czytelny dashboard webowy w **Razor Pages** (HTML + CSS bez ciężkiego JS) prezentujący statystyki kampanii i postęp zadań w tle.

---

## 2. Diagram Architektury Docelowej

```mermaid
flowchart LR
    Browser["Przeglądarka / Klient API"] -->|"HTTPS / WSS"| Nginx["Nginx Reverse Proxy"]
    Nginx -->|"HTTP + X-Forwarded-*"| WebApi["CampaignForge API + Razor Pages (.NET 10)"]

    WebApi -->|"EF Core 10 + Dapper"| SqlServer[("SQL Server (Dane + Hangfire + Outbox)")]
    WebApi -->|"HybridCache (L1 + L2)"| Redis[("Redis Cache")]
    WebApi -->|"REST + Polly v8 + traceparent"| PyService["Python Analytics Service (FastAPI + Pandas)"]
    WebApi -->|"Publish Events"| Rabbit["RabbitMQ (Opcjonalnie M11)"]
    Rabbit -->|"Consume RFM Jobs"| PyService
    PyService -->|"SQLAlchemy / Odczyt"| SqlServer

    WebApi -->|"OTLP Traces & Metrics"| OTel["OpenTelemetry Collector / Dashboard"]
    PyService -->|"OTLP Traces"| OTel
```

---

## 3. Wstępny Diagram Bazy Danych (ERD)

```mermaid
erDiagram
    USERS ||--o{ CAMPAIGNS : "tworzy i zarządza"
    USERS ||--o{ AUDIT_LOGS : "generuje"
    CUSTOMERS ||--o{ CONSENTS : "posiada"
    CUSTOMERS ||--o{ CUSTOMER_TRANSACTIONS : "realizuje"
    CUSTOMERS ||--o{ SEGMENT_MEMBERSHIPS : "należy do"
    SEGMENTS ||--o{ SEGMENT_MEMBERSHIPS : "zawiera"
    SEGMENTS ||--o{ CAMPAIGNS : "targetuje"
    CAMPAIGNS ||--o{ CAMPAIGN_EXECUTIONS : "uruchamia"
    IMPORT_BATCHES ||--o{ CUSTOMERS : "importuje"

    CUSTOMERS {
        uniqueidentifier Id PK
        nvarchar Email UK
        nvarchar FullName
        nvarchar City
        nvarchar SegmentRfmCode
        datetime2 CreatedAtUtc
        rowversion RowVersion
    }
    CONSENTS {
        uniqueidentifier Id PK
        uniqueidentifier CustomerId FK
        nvarchar Channel
        bit IsGranted
        datetime2 UpdatedAtUtc
    }
    SEGMENTS {
        uniqueidentifier Id PK
        nvarchar Name
        nvarchar RulesJson
        int CachedMemberCount
        datetime2 LastEvaluatedAtUtc
    }
    CAMPAIGNS {
        uniqueidentifier Id PK
        uniqueidentifier SegmentId FK
        uniqueidentifier OwnerUserId FK
        nvarchar Title
        nvarchar Status
        decimal BudgetAmount
        datetime2 ScheduledAtUtc
        rowversion RowVersion
    }
    CAMPAIGN_EXECUTIONS {
        uniqueidentifier Id PK
        uniqueidentifier CampaignId FK
        int TargetCount
        int ProcessedCount
        int FailedCount
        nvarchar State
        datetime2 StartedAtUtc
    }
```

---

## 4. Ewolucja Projektu Krok po Kroku (Moduł 1 -> Moduł 12)

| Moduł | Przyrost kodu w `project/` | Kluczowe nowe elementy techniczne |
|:---:|:---|:---|
| **M01** | `CampaignForge.Cli` | Szablon solucji, generator syntetycznych klientów (`Bogus`), walidator JSON/CSV, `IDisposable`, `Result<T>` |
| **M02** | `CampaignForge.Domain` | Encje z niezmiennikami, Value Objects (`Email`, `Money`), generyczny wzorzec *Specification*, zdarzenia domenowe, LINQ |
| **M03** | `CampaignForge.Application` | Use Case'y, własny lekki dispatcher/Mapperly, DI, Options Pattern, **Serilog**, potok importu `Channel<T>` z `CancellationToken` |
| **M04** | `CampaignForge.Api` + `CampaignForge.Web` | Endpointy REST (Controllers & Minimal APIs), `ProblemDetails`, **FluentValidation**, OpenAPI 3.1 + Scalar, panel **Razor Pages** |
| **M05** | `CampaignForge.Infrastructure` | `CampaignForgeDbContext`, konfiguracje Fluent API, migracje SQL Server, `RowVersion`, indeksy z planów SSMS, raporty **Dapper** |
| **M06** | `CampaignForge.UnitTests` + `IntegrationTests` | Testy jednostkowe (**xUnit + NSubstitute**), testy API + bazy (**WebApplicationFactory + Testcontainers SQL Server**), `.editorconfig` |
| **M07** | Warstwa Bezpieczeństwa w `Api` i `Web` | **Identity**, Cookies + JWT (Refresh Tokens), Role/Claims, Policy-Based Auth (IDOR protection), **Rate Limiting**, `AuditLogs`, OWASP |
| **M08** | Przetwarzanie w tle i Obserwowalność | **Hangfire** (wysyłka i przeliczanie segmentów), **Redis + HybridCache**, **Polly v8**, **SignalR** na żywo, **OpenTelemetry** + Health Checks |
| **M09** | `services/python-analytics` | Mikroserwis **FastAPI + Pydantic v2 + Pandas + SQLAlchemy + Pytest**, endpoint scoringu RFM wywoływany z .NET z `traceparent` |
| **M10** | Konteneryzacja, Linux i Automatyzacja | Multi-stage `Dockerfile` (non-root), `docker-compose.yml` z **Nginx** (TLS + WebSockets), workflowy **GitHub Actions CI/CD** |
| **M11** | `infra/` (Kolejki, Azure, Terraform, K8s) | Opcjonalna kolejka **RabbitMQ** z Outbox, kod **Terraform** dla **Azure Container Apps / Key Vault**, manifesty **Kubernetes** |
| **M12** | Finalizacja Portfolio | Generator danych demo 1-komendą, wzorowe `README.md`, diagramy C4/ERD, ADR, audyt OWASP, skan podatności i obrona |

---

## 5. Docelowa Struktura Repozytorium Portfolio (`project/`)

```text
project/
├── CampaignForge.slnx
├── Directory.Build.props
├── .editorconfig
├── docker-compose.yml
├── .env.example
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
├── src/
│   ├── CampaignForge.Domain/
│   ├── CampaignForge.Application/
│   ├── CampaignForge.Infrastructure/
│   ├── CampaignForge.Api/
│   ├── CampaignForge.Web/          # Panel administracyjny SSR (Razor Pages + HTML/CSS)
│   └── CampaignForge.Cli/          # Narzędzie CLI (od Modułu 1)
├── services/
│   └── python-analytics/           # Mikroserwis FastAPI + Pandas + Pytest (Moduł 9)
│       ├── app/
│       ├── tests/
│       ├── pyproject.toml
│       └── Dockerfile
├── tests/
│   ├── CampaignForge.UnitTests/
│   └── CampaignForge.IntegrationTests/
├── infra/
│   ├── nginx/
│   ├── terraform/                  # Azure IaC (Moduł 11)
│   └── k8s/                        # Manifesty Kubernetes (Moduł 11)
└── docs/
    ├── adr/                        # Architecture Decision Records
    ├── architecture.md
    ├── database-erd.md
    └── security-checklist.md
```

---

## 6. Lista Wymaganych Artefaktów Końcowych i Kryteria Zaliczenia Projektu

Aby projekt **CampaignForge** został uznany za gotowy do umieszczenia w CV i wysłania rekruterom, w Module 12 musi spełnić **wszystkie** poniższe warunki:

1. **Uruchamialność 1-komendową:** Czyste uruchomienie całego stosu lokalnie przez `docker compose up --build` wraz z automatycznym zasileniem bazy syntetycznymi danymi demo.
2. **Kompletne `README.md` + Instrukcja uruchomienia:** Jasny opis problemu biznesowego, stosu technologicznego, architektury, konfiguracji `.env.example` i przykładowych zapytań.
3. **Dokumentacja techniczna i ADR:** Diagram architektury, diagram ERD bazy SQL Server, dokumentacja endpointów (OpenAPI 3.1 / Scalar) oraz min. 4 zapisane decyzje architektoniczne (ADR).
4. **Jakość i testy:** Przechodzący bezbłędnie w CI zestaw testów jednostkowych (xUnit + NSubstitute), integracyjnych (WebApplicationFactory + Testcontainers) oraz testów serwisu Pythonowego (Pytest).
5. **Bezpieczeństwo (Checklista OWASP):** Zero sekretów w historii Git, aktywne Rate Limiting, poprawna autoryzacja zasobowa na wszystkich endpointach, brak luk w `dotnet list package --vulnerable`, bezpieczne flagi kontenerów (non-root) oraz konfiguracja nagłówków Nginx.
6. **Obrona projektu:** Pomyślnie zaliczona symulacja Code Review i rozmowy technicznej na temat kompromisów zastosowanych w systemie.
