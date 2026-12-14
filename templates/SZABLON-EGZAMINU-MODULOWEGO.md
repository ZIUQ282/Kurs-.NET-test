# Szablon Egzaminu Modułowego i Code Review

> **Moduł:** `MXX — <Nazwa modułu>`  
> **Warunek przystąpienia:** Zaliczone wszystkie lekcje modułu (`X.1`–`X.N`).  
> **Zasada bramki modułowej:** Przejście do kolejnego modułu następuje wyłącznie po uzyskaniu **min. 10/14 punktów** w Code Review (z **0 błędami krytycznymi** w poprawności lub bezpieczeństwie) oraz pozytywnym zaliczeniu testu teoretycznego.

---

## Część 1: Test Przekrojowy (15–20 Pytań Problemowych)
*Pytania otwarte oraz wielokrotnego wyboru sprawdzające zrozumienie najważniejszych mechanizmów modułu, bez podchwytliwych definicji pamięciowych.*

1. `<Pytanie 1 — mechanizm pod maską>`
2. `<Pytanie 2 — wybór architektoniczny>`
3. `<Pytanie 3 — analiza błędu / bezpieczeństwa>`
*(... do 15–20 pytań)*

---

## Część 2: Zadanie Programistyczne (Bez Gotowego Rozwiązania)

### Kontekst biznesowy i wymagania funkcjonalne
*Opis problemu do rozwiązania w czystym C# / ASP.NET Core / SQL / Pythonie, bezpośrednio powiązanego z modułem oraz rozbudową systemu **CampaignForge**.*

### Wymagania techniczne i ograniczenia
- Wymaganie 1 (np. bezpieczeństwo / obsługa błędów / wydajność)
- Wymaganie 2 (np. testy jednostkowe lub integracyjne)
- Wymaganie 3 (np. brak ostrzeżeń kompilatora i czysta struktura projektu)

### Jak oddać rozwiązanie?
Umieść kod w katalogu `modules/MXX-.../exam/` (lub odpowiednim przyroście `project/`), upewnij się że przechodzi `dotnet build` / `dotnet test`, i zgłoś gotowość do Code Review.

---

## Część 3: Raport Instruktora z Code Review (Wypełniany po oddaniu kodu)

### Wyniki punktowe (Skala 0–2 pkt / kryterium, max 14 pkt)

| # | Kryterium | Punkty (0–2) | Uwagi szczegółowe instruktora |
|:-:|:---|:---:|:---|
| **1** | Poprawność działania | `_/2` | |
| **2** | Zrozumienie zastosowanych mechanizmów | `_/2` | |
| **3** | Jakość kodu | `_/2` | |
| **4** | Czytelność i struktura projektu | `_/2` | |
| **5** | Obsługa błędów | `_/2` | |
| **6** | Bezpieczeństwo | `_/2` | |
| **7** | Zastosowanie dobrych praktyk | `_/2` | |
| **Σ** | **RAZEM (Próg zaliczenia: 10/14)** | **`_/14`** | **Status:** `[ ] Zaliczony / [ ] Do poprawy` |

### Konkretne punkty do poprawy (Protokół 5 kroków — bez gotowego rozwiązania)
1. **Problem / lokalizacja:** `<Plik i linia>` -> **Dlaczego to błąd:** `<Wyjaśnienie konsekwencji>` -> **Wskazówka:** `<Naprowadzenie bez gotowca>`
