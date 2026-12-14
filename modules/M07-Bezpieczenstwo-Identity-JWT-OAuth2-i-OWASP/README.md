# Moduł 7: Bezpieczeństwo Aplikacji — Identity, JWT, OAuth 2.0/OIDC i OWASP Top 10

- **Budżet czasu:** `26h`
- **Wymagania wstępne:** Zaliczone **Moduł 4** oraz **Moduł 5**
- **Cel modułu:** Implementacja bezpiecznego uwierzytelniania i autoryzacji (**ASP.NET Core Identity**, **Cookies**, **JWT** z Refresh Tokenami, **OAuth 2.0 / OIDC**, **Role/Claims/Policies**), zarządzanie sekretami oraz praktyczna ochrona przed podatnościami **OWASP Top 10** i bezpieczna obsługa PII.
- **Przyrost w projekcie CampaignForge:** Pełny system ról i kont, hybrydowe AuthN/AuthZ (Cookies dla Razor Pages + JWT dla API), ochrona przed IDOR, Rate Limiting oraz tabela `AuditLogs`.

## Struktura katalogu modułu
- `lessons/` — materiały lekcyjne (`7.1`–`7.7`)
- `exercises/` — ćwiczenia z zabezpieczania aplikacji
- `exam/` — audyt luk bezpieczeństwa + Code Review

## Lista kontrolna lekcji
- [ ] `7.1` Fundamenty AuthN/AuthZ, bezpieczne hashowanie haseł (`Argon2id`/`PBKDF2`) i Secrets Management
- [ ] `7.2` **ASP.NET Core Identity** i Cookies Auth — cykl życia sesji, lockout, ochrona konta
- [ ] `7.3` **JWT** dla REST API — podpisywanie, walidacja tokenów, Refresh Tokens i unieważnianie
- [ ] `7.4` **Role, Claims i Policy-Based Authorization** — autoryzacja zasobowa (`IAuthorizationHandler`)
- [ ] `7.5` **OAuth 2.0 i OpenID Connect (OIDC)** — Authorization Code + PKCE, Client Credentials, zewnętrzne IdP
- [ ] `7.6` **OWASP Top 10 w .NET (cz. 1)** — SQL Injection, XSS/CSP, CSRF, Mass Assignment
- [ ] `7.7` **OWASP Top 10 w .NET (cz. 2)** — SSRF, CORS, **Rate Limiting**, ochrona danych PII i audyt bezpieczeństwa
- [ ] **Egzamin Modułu 7 + Code Review**
