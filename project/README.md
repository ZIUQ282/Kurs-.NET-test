# Katalog Roboczy Projektu Portfolio: „CampaignForge”

W tym katalogu będziemy budować przyrostowo, moduł po module (od **Modułu 1** aż do **Modułu 12**), kompletną aplikację:

**CampaignForge — System Zarządzania Kampaniami Marketingowymi i Segmentacją Klientów**

> [!IMPORTANT]
> Kod źródłowy powstanie stopniowo w trakcie realizowania kolejnych modułów (zgodnie z planem opisanym w [`../docs/04-PROJEKT-KONCOWY-SPEC.md`](../docs/04-PROJEKT-KONCOWY-SPEC.md)).  
> Wszelkie dane klientów i transakcji będą **w 100% syntetyczne** (`Bogus` w .NET, `Faker`/`Pandas` w Pythonie).

## Planowane etapy rozbudowy

- **Moduł 1:** `CampaignForge.slnx` + `src/CampaignForge.Cli/` (parser i generator syntetycznych klientów)
- **Moduł 2:** `src/CampaignForge.Domain/` (encje z niezmiennikami, Value Objects, reguły segmentacji LINQ)
- **Moduł 3:** `src/CampaignForge.Application/` (Use Case'y, DI, Options Pattern, Serilog, `Channel<T>`)
- **Moduł 4:** `src/CampaignForge.Api/` + `src/CampaignForge.Web/` (REST API + Scalar + panel SSR w Razor Pages)
- **Moduł 5:** `src/CampaignForge.Infrastructure/` (SQL Server, EF Core 10, migracje, indeksy, raporty Dapper)
- **Moduł 6:** `tests/CampaignForge.UnitTests/` + `tests/CampaignForge.IntegrationTests/` (xUnit, NSubstitute, Testcontainers)
- **Moduł 7:** Pełne zabezpieczenie (Identity, JWT + Cookies, Role/Claims/Policies, Rate Limiting, AuditLog)
- **Moduł 8:** Hangfire, Redis (`HybridCache`), Polly v8, SignalR, OpenTelemetry
- **Moduł 9:** `services/python-analytics/` (FastAPI + Pydantic v2 + Pandas RFM scoring + Pytest)
- **Moduł 10:** `Dockerfile`, `docker-compose.yml`, `infra/nginx/`, `.github/workflows/`
- **Moduł 11:** `RabbitMQ` (Outbox), `infra/terraform/` (Azure), `infra/k8s/`
- **Moduł 12:** Finalizacja dokumentacji portfolio, generator demo, audyt OWASP i obrona końcowa
