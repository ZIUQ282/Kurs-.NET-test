# Moduł 8: Zadania w Tle, Cache (Redis), Odporność (Polly), SignalR i Obserwowalność

- **Budżet czasu:** `18h`
- **Wymagania wstępne:** Zaliczone **Moduł 6** oraz **Moduł 7**
- **Cel modułu:** Wyprowadzenie ciężkiej pracy poza żądanie HTTP (`BackgroundService` vs **Hangfire**), wielopoziomowe cachowanie z **Redis** i **`HybridCache`**, odporność sieciowa z **Polly v8**, aktualizacje na żywo w **SignalR** oraz pełna obserwowalność przez **OpenTelemetry**.
- **Przyrost w projekcie CampaignForge:** Cykliczne zadania w Hangfire, cache segmentów w Redis/HybridCache, postęp kampanii na żywo przez SignalR, Health Checks i telemetria OpenTelemetry.

## Struktura katalogu modułu
- `lessons/` — materiały lekcyjne (`8.1`–`8.5`)
- `exercises/` — ćwiczenia praktyczne
- `exam/` — egzamin modułowy i arkusz Code Review

## Lista kontrolna lekcji
- [ ] `8.1` Zadania w tle — `IHostedService`/`BackgroundService` vs **Hangfire** (cron, kolejki, trwałość)
- [ ] `8.2` Caching wielopoziomowy — `IMemoryCache`, **Redis** (`IDistributedCache`) i **`HybridCache`**
- [ ] `8.3` Odporność na awarie — **Polly v8** i `Microsoft.Extensions.Http.Resilience` (Retry, Circuit Breaker, Timeout)
- [ ] `8.4` Komunikacja w czasie rzeczywistym — **SignalR** (Hubs, grupy i pasek postępu w Razor Pages)
- [ ] `8.5` Obserwowalność — **OpenTelemetry** (Traces, Metrics, Logs), Health Checks oraz wprowadzenie do **Elasticsearch/OpenSearch**
- [ ] **Egzamin Modułu 8 + Code Review**
