# Moduł 10: DevOps — Docker, Compose, Linux, Nginx i CI/CD (GitHub Actions)

- **Budżet czasu:** `24h`
- **Wymagania wstępne:** Zaliczone **Moduł 8** oraz **Moduł 9**
- **Cel modułu:** Tworzenie bezpiecznych, wieloetapowych obrazów **Docker**, orkiestracja w **Docker Compose**, konfiguracja i hardening serwera **Linux** (SSH, `ufw`, `systemd`), wystawienie aplikacji za **Nginx** (TLS + WebSockets + `ForwardedHeaders`) oraz pełna automatyzacja **CI/CD w GitHub Actions**.
- **Przyrost w projekcie CampaignForge:** Wieloetapowe `Dockerfile`, `docker-compose.yml`, konfiguracja Nginx oraz workflowy `.github/workflows/ci.yml` i `cd.yml`.

## Struktura katalogu modułu
- `lessons/` — materiały lekcyjne (`10.1`–`10.6`)
- `exercises/` — laboratoria Docker/Linux/CI-CD
- `exam/` — egzamin modułowy i arkusz Code Review

## Lista kontrolna lekcji
- [ ] `10.1` Zaawansowany **Docker** dla .NET 10 i Pythona — multi-stage builds, obrazy chiseled/non-root i optymalizacja warstw
- [ ] `10.2` Orkiestracja w **Docker Compose** — sieci, wolumeny, healthchecks i lokalne środowisko CampaignForge
- [ ] `10.3` Administracja **Linuxem** pod wdrożenia — SSH (klucze, hardening), `ufw`, uprawnienia, `systemd`, analiza logów
- [ ] `10.4` **Nginx** jako Reverse Proxy — TLS/HTTPS, nagłówki `X-Forwarded-*`, obsługa WebSocket dla SignalR i kompresja
- [ ] `10.5` Pipeline **CI w GitHub Actions** — automatyczny build, testy (xUnit + Testcontainers + Pytest), skan podatności i push do GHCR
- [ ] `10.6` Pipeline **CD w GitHub Actions** — zautomatyzowany deploy na Linuxa przez SSH, sekrety i strategia rollbacku
- [ ] **Egzamin Modułu 10 + Code Review**
