# Moduł 4: ASP.NET Core — REST API, Minimal APIs, Razor Pages i MVC

- **Budżet czasu:** `28h`
- **Wymagania wstępne:** Zaliczony **Moduł 3**
- **Cel modułu:** Opanowanie potoku HTTP i Middleware w ASP.NET Core 10, projektowanie REST API z `ProblemDetails` i **FluentValidation**, dokumentowanie przez natywny **OpenAPI 3.1 + Scalar** oraz budowanie interfejsów SSR w **Razor Pages** i **MVC** (bez ciężkiego JS).
- **Przyrost w projekcie CampaignForge:** `CampaignForge.Api` (endpointy REST + FluentValidation + OpenAPI/Scalar) oraz `CampaignForge.Web` (panel administracyjny SSR w Razor Pages).

## Struktura katalogu modułu
- `lessons/` — materiały lekcyjne (`4.1`–`4.8`)
- `exercises/` — ćwiczenia praktyczne ucznia
- `exam/` — egzamin modułowy i arkusz Code Review

## Lista kontrolna lekcji
- [ ] `4.1` Architektura HTTP/HTTPS, serwer Kestrel i potok żądań (Middleware Pipeline)
- [ ] `4.2` Projektowanie REST API — zasoby, metody HTTP, kody statusu i `ProblemDetails` (RFC 9457)
- [ ] `4.3` Controllers Web API — Routing, Model Binding, `ApiController` i Action Results
- [ ] `4.4` Minimal APIs w .NET 10 — `TypedResults`, `RouteGroupBuilder`, Endpoint Filters
- [ ] `4.5` DTO, walidacja danych (Data Annotations vs **FluentValidation**) i Filtry ASP.NET Core
- [ ] `4.6` Dokumentacja kontraktu — natywny **OpenAPI 3.1 + Scalar** (oraz jak czytać starsze konfiguracje Swagger/Swashbuckle)
- [ ] `4.7` Server-Side Rendering bez ciężkiego JS — **Razor Pages** (PageModel, Tag Helpers, formularze)
- [ ] `4.8` **ASP.NET Core MVC** i kryteria wyboru architektury webowej (Web API vs Minimal API vs Razor Pages vs MVC)
- [ ] **Egzamin Modułu 4 + Code Review**
