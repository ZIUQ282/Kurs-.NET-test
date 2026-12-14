# Metodyka Nauczania, Struktura Lekcji i Zasady Oceniania

Kurs jest prowadzony w formule **indywidualnego mentoringu inżynierskiego (jedna lekcja na raz)**. Nie przeskakujemy tematów bez zrozumienia fundamentów i nie zaliczamy zadań wyłącznie dlatego, że kod „jakoś się kompiluje”.

---

## 1. Obowiązkowa Struktura Każdej Lekcji (12 Punktów)

Każda pojedyncza lekcja (od `1.1` do `12.4`) dostarczana jest według ścisłego standardu określonego w [`templates/SZABLON-LEKCJI.md`](../templates/SZABLON-LEKCJI.md):

1. **Tytuł lekcji** — numer i jasne określenie tematu.
2. **Cele nauki** — konkretne umiejętności weryfikowalne po lekcji.
3. **Wymagania wstępne** — co musisz już umieć zanim zaczniesz.
4. **Wyjaśnienie teorii** — głębokie wyjaśnienie *dlaczego* mechanizm działa w ten sposób (z porównaniem do C++/Pythona/SQL/Linuxa tam, gdzie to przyspiesza naukę).
5. **Omówienie technologii** — do czego służy narzędzie/biblioteka, jak działa pod spodem, kiedy go używać, a kiedy nie (w tym wyraźne zaznaczenie przestarzałych alternatyw).
6. **Przykłady kodu** — kompletne, poprawne i uruchamialne fragmenty w .NET 10 / C# 14 (lub Python 3.12+).
7. **Wyjaśnienie kodu** — analiza kluczowych klas, metod, słów kluczowych i zachowania w runtime.
8. **Praktyczne zastosowania** — prawdziwe scenariusze produkcyjne i powiązanie z projektem **CampaignForge**.
9. **Typowe błędy** — najczęstsze pułapki juniorów wraz ze sposobem diagnozowania w debuggerze i logach.
10. **Ćwiczenia praktyczne** — zadania koderskie do samodzielnego napisania przez ucznia.
11. **Zadanie kontrolne** — zadanie weryfikujące głębsze zrozumienie (bez podanego rozwiązania).
12. **Kryteria zaliczenia** — jawne warunki, po których spełnieniu przechodzimy dalej.

---

## 2. Mechanizmy Weryfikacji Wiedzy i Umiejętności

### Po każdej pojedynczej lekcji:
- **Krótki quiz teoretyczny** (3–5 pytań sprawdzających rozumienie mechanizmów, a nie pamięć definicji).
- **Pytania sprawdzające zrozumienie kodu** (np. *„Co dokładnie wypisze ten kod i dlaczego?”, „Która linia wywoła błąd lub wyciek pamięci?”*).
- **Zadanie praktyczne + weryfikacja rozwiązania przez instruktora** (kompilacja, uruchomienie i sprawdzenie jakości kodu).

### Po każdym z 12 modułów:
- **Test przekrojowy z całego modułu** (15–20 pytań problemowych i architektonicznych).
- **Zadanie programistyczne bez gotowego rozwiązania** (zbudowanie lub naprawa działającego modułu w oparciu o wymagania biznesowe).
- **Pełne Code Review Twojego kodu** (według poniższej 7-punktowej rubryki).
- **Bramka modułowa:** Nie przechodzimy do kolejnego modułu, dopóki nie potwierdzimy pełnego opanowania kluczowych mechanizmów modułu bieżącego.

---

## 3. Rubryka Oceniania i Code Review (7 Kryteriów)

Każde zadanie projektowe i egzamin modułowy oceniane jest według 7 filarów (skala 0–2 pkt na kryterium, razem maks. **14 pkt**; próg zaliczenia modułu: **min. 10 pkt oraz 0 błędów krytycznych w bezpieczeństwie i poprawności działania**):

| # | Kryterium | 0 pkt (Wymaga poprawy) | 1 pkt (Poprawnie z uwagami) | 2 pkt (Poziom produkcyjny Junior+) |
|:---:|:---|:---|:---|:---|
| **1** | **Poprawność działania** | Program nie realizuje wymagań lub pada na przypadkach brzegowych. | Działa dla głównej ścieżki, pomija pojedyncze przypadki brzegowe. | Spełnia wszystkie wymagania biznesowe i odpornie obsługuje przypadki brzegowe. |
| **2** | **Zrozumienie mechanizmów** | Kod skopiowany bez zrozumienia; błędy w odpowiedziach na pytania kontrolne. | Rozumie większość użytych narzędzi, ale myli niuanse (np. cykle życia DI, tracking EF). | Świadomie uzasadnia każdy wybór konstrukcji języka i API frameworka. |
| **3** | **Jakość kodu** | Duplikacja logiki, złe nazwy, ogromne metody robiące wszystko. | Kod w miarę czysty, drobne naruszenia SOLID lub konwencji C#. | Czyste, zwięzłe metody, dobre nazewnictwo, brak zbędnej złożoności. |
| **4** | **Czytelność i struktura** | Wszystko w jednym pliku, mieszanie warstw (np. SQL w kontrolerze). | Logiczny podział na pliki, drobne zgrzyty w zależnościach między projektami. | Przejrzysta struktura katalogów, poprawny kierunek zależności między warstwami. |
| **5** | **Obsługa błędów** | Puste `catch {}`, zwracanie `200 OK` przy błędzie, wyciek stack trace. | Podstawowe łapanie wyjątków, miejscami niespójny format odpowiedzi błędu. | Deterministyczna obsługa błędów (`ProblemDetails`, `Result<T>`, właściwe kody HTTP i logi). |
| **6** | **Bezpieczeństwo** | Sekrety w kodzie, SQL Injection, brak autoryzacji / IDOR, logowanie haseł/PII. | Brak rażących luk krytycznych, ale brakuje walidacji brzegowej lub limitów. | Pełna walidacja wejścia, szczelna autoryzacja zasobowa, brak wycieków PII i sekretów. |
| **7** | **Dobre praktyki** | Brak `CancellationToken`, blokujące `.Result`, brak testów, ignorowane warningi. | Użycie większości standardów, pojedyncze braki w testach lub dokumentacji. | `async/await` z `CancellationToken`, czyste DTO, testy pokrywające kluczową logikę. |

---

## 4. 5-Krokowy Protokół Korygowania Błędów

Kiedy w Twoim rozwiązaniu pojawi się błąd logiczny, architektoniczny lub bezpieczeństwa, instruktor stosuje **ścisłą procedurę**:

1. **Wskazanie konkretnego problemu** — dokładny plik, linia lub zachowanie endpointu/zapytania.
2. **Wyjaśnienie *dlaczego* jest to błąd** — jakie są konsekwencje na produkcji (np. *wyścig danych, luka bezpieczeństwa IDOR, problem N+1 w SQL, Captive Dependency*).
3. **Naprowadzająca wskazówka bez gotowego rozwiązania** — nakierowanie na właściwy mechanizm lub dokumentację Microsoft Learn.
4. **Samodzielna poprawa kodu przez ucznia** — modyfikujesz kod i ponownie poddajesz go weryfikacji.
5. **Rozwiązanie referencyjne wyłącznie w ostateczności** — pokazujemy wzorzec dopiero wtedy, gdy po kolejnych próbach i wskazówkach nadal utkniesz w martwym punkcie, po czym wspólnie analizujemy różnice.
