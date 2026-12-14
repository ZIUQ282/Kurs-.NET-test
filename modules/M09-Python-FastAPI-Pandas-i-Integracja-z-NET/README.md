# Moduł 9: Python jako Uzupełnienie .NET — FastAPI, Pandas i Integracja

- **Budżet czasu:** `22h`
- **Wymagania wstępne:** Podstawy Pythona + zaliczony **Moduł 4** (zalecany **Moduł 8**)
- **Cel modułu:** Pisanie produkcyjnego kodu w Pythonie (`venv`/`uv`, `typing`, **Pydantic v2**, **Pandas**, **SQLAlchemy 2.0**, **FastAPI**, **HTTPX**, **Pytest**) oraz bezpieczna, odporna integracja z aplikacją .NET 10 przez REST API i wspólne śledzenie `traceparent`.
- **Przyrost w projekcie CampaignForge:** `services/python-analytics` — mikroserwis czyszczenia danych i scoringu RFM wywoływany przez `CampaignForge.Api` z użyciem Polly v8.

## Struktura katalogu modułu
- `lessons/` — materiały lekcyjne (`9.1`–`9.6`)
- `exercises/` — ćwiczenia w Pythonie i integracji C#
- `exam/` — egzamin modułowy i arkusz Code Review

## Lista kontrolna lekcji
- [ ] `9.1` Profesjonalny Python — `venv`/`uv`, ścisłe typowanie (`typing`, `mypy`/`ruff`) i OOP
- [ ] `9.2` **Pydantic v2** i **Pandas** — walidacja schematów, czyszczenie masowych plików CSV i scoring RFM
- [ ] `9.3` **SQLAlchemy 2.0** — mapowanie i bezpieczne zapytania do relacyjnej bazy danych z Pythona
- [ ] `9.4` **FastAPI** i **HTTPX** — budowa asynchronicznego mikroserwisu analitycznego i dokumentacja OpenAPI
- [ ] `9.5` Testowanie w **Pytest** — fixtures, mockowanie, testowanie endpointów FastAPI i reguł Pandas
- [ ] `9.6` Integracja **.NET 10 <-> Python FastAPI** — typowany `HttpClient` + Polly v8, korelacja logów i uwierzytelnianie M2M
- [ ] **Egzamin Modułu 9 + Code Review**
