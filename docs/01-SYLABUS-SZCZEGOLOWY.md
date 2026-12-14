# Szczegółowy Sylabus Kursu C# 14 i Ekosystemu .NET 10 LTS

Dokument zawiera kompletny rozkład wszystkich **12 modułów (73 lekcji — 274 godziny nauki)**: wymagania wstępne, budżet godzinowy, cele kształcenia, pełny stack technologiczny, zakres każdej pojedynczej lekcji (z nawiązaniem do Twojej wiedzy z C++, Pythona, SQL oraz Linuxa), przyrost projektu **CampaignForge** oraz strukturę egzaminu modułowego.

---

## Moduł 1: Fundamenty C# 14 i Platformy .NET 10 (Most z C++ i Pythona)

- **Wymagania wstępne:** Podstawowa znajomość programowania w C++ i Pythonie (zmienne, warunki, pętle, funkcje).
- **Budżet czasu:** **18h** (5h teoria i analiza mechanizmów, 8h ćwiczenia przy kodzie, 3h projekt cząstkowy, 2h egzamin modułowy i Code Review).
- **Technologie:** **.NET 10 SDK & CLI**, **C# 14**, **CLR / JIT / Native AOT**, **NuGet**, `System.Text.Json`, `Bogus`.
- **Cele kształcenia:**
  - Rozumienie działania środowiska uruchomieniowego CLR, kodu pośredniego IL oraz kompilacji JIT (w kontraście do kompilacji natywnej C++ i interpretera CPython).
  - Biegłe zarządzanie solucjami (`.sln` / `.slnx`), projektami (`.csproj`) i pakietami NuGet z poziomu CLI (`dotnet`).
  - Świadome rozróżnianie typów wartościowych (stos / inline) i referencyjnych (sterta zarządzana przez Garbage Collector), `record` vs `class` vs `struct` oraz pełna obsługa Nullable Reference Types (`?`).
  - Bezpieczna obsługa plików, strumieni, formatu JSON i hierarchii wyjątków z deterministycznym zwalnianiem zasobów (`IDisposable` / `using`).

### Zakres poszczególnych lekcji (Moduł 1)

1. **Lekcja 1.1: Architektura .NET 10 LTS, CLR, IL, JIT/AOT oraz .NET CLI (`dotnet`) i NuGet**
   - Jak powstaje i uruchamia się program w .NET (C# -> Roslyn -> IL -> RyuJIT -> kod maszynowy) vs `g++` i `python3`.
   - Cykl wydawniczy LTS vs STS (dlaczego .NET 10 LTS to standard produkcyjny, a .NET 8/9 zakończyły wsparcie w listopadzie 2026).
   - Praca z CLI: `dotnet new`, `dotnet sln`, `dotnet add package`, `Directory.Build.props`, struktura nowoczesnego pliku `.csproj`.
2. **Lekcja 1.2: System typów w C# 14 — Value vs Reference Types, `struct`, `record`, `Nullable` (`?`)**
   - Stos i sterta w .NET vs ręczne wskaźniki/referencje w C++ i dynamiczne referencje obiektów w Pythonie.
   - Niemutowalne modele danych (`record`, `record struct`, `readonly struct`), boxing/unboxing i koszt alokacji.
   - Nullable Reference Types: eliminacja błędu `NullReferenceException` na etapie kompilacji (`?`, `??`, `??=`, `?.`, analiza statyczna kompilatora).
3. **Lekcja 1.3: Składnia C# w porównaniu z C++ i Pythonem — `var`, pattern matching, `Span<T>` i kolekcje podstawowe**
   - Silne statyczne typowanie z inferencją (`var`, target-typed `new()`), krotki (`ValueTuple`), interpolacja i `Raw String Literals`.
   - Zaawansowany Pattern Matching (`switch` expressions, property patterns, list patterns) zastępujący rozbudowane drabinki `if-else`.
   - Podstawowe kolekcje generyczne (`List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`) oraz bezalokacyjne wycinki pamięci `Span<T>` / `ReadOnlySpan<T>`.
4. **Lekcja 1.4: Kontrola przepływu, obsługa wyjątków (`try-catch-finally`, `IDisposable`/`using`) i wzorzec Result**
   - Jak działa odwijanie stosu przy wyjątkach (koszt wydajnościowy wyjątków w .NET), filtry `when`, własne wyjątki domenowe.
   - Garbage Collector (generacje 0, 1, 2, LOH) a zasoby niezarządzane — dlaczego `IDisposable` i `using` pełnią w C# rolę znaną z destruktorów/RAII w C++.
   - Kiedy rzucać wyjątek, a kiedy zwrócić jawny obiekt wyniku (`Result<T>`) przy błędach walidacji biznesowej.
5. **Lekcja 1.5: Praca z plikami, strumieniami (`StreamReader`, `System.Text.Json`) i konsolowym I/O**
   - Kodowania znaków (UTF-8), bezpieczne ścieżki (`Path.Combine`), czytanie dużych plików linia po linii bez ładowania całości do RAM.
   - Serializacja i deserializacja JSON przy użyciu `System.Text.Json` (`JsonSerializerOptions`, atrybuty, polityki nazewnictwa).
6. **Lekcja 1.6: Projekt cząstkowy: `CampaignForge.Cli` — walidator i generator syntetycznych rekordów klientów**
   - Budowa narzędzia CLI w solucji `CampaignForge`, które generuje paczkę syntetycznych profili klientów (`Bogus`), zapisuje/wczytuje pliki JSON i CSV, waliduje poprawność adresów e-mail, zgód marketingowych i kwot zakupów oraz generuje raport odrzuceń.

- **Egzamin Modułu 1:**
  - *Test:* 15 pytań przekrojowych (CLR/GC, Value vs Reference, Nullable, `IDisposable`, wycinki pamięci).
  - *Zadanie bez gotowca:* Napisanie konsolowego normalizatora i deduplikatora wsadowych plików kontaktowych odpornego na uszkodzone wiersze.
  - *Fokus Code Review:* Poprawność zarządzania strumieniami (`using`), brak ostrzeżeń kompilatora Nullable, czytelny podział odpowiedzialności i brak wycieków wyjątków.

---

## Moduł 2: Programowanie Obiektowe, SOLID, Generics, Delegaty i LINQ

- **Wymagania wstępne:** Ukończony i zaliczony Moduł 1.
- **Budżet czasu:** **24h** (6h teoria, 11h ćwiczenia praktyczne, 4h projekt cząstkowy, 3h egzamin modułowy i Code Review).
- **Technologie:** **C# 14 OOP**, **SOLID**, **Generics**, **Delegates & Events**, **LINQ to Objects**.
- **Cele kształcenia:**
  - Tworzenie bogatych modeli domenowych chroniących swoje niezmienniki (zamiast tzw. anemicznych worków z publicznymi setterami).
  - Rozumienie kiedy użyć `interface`, kiedy `abstract class`, a kiedy kompozycji.
  - Stosowanie wszystkich 5 zasad SOLID do rozwiązywania rzeczywistych problemów utrzymaniowych, bez sztucznego przeinżynierowania.
  - Projektowanie komponentów generycznych, wykorzystywanie delegatów i zdarzeń oraz pisanie wydajnych zapytań LINQ ze zrozumieniem *Deferred Execution*.

### Zakres poszczególnych lekcji (Moduł 2)

1. **Lekcja 2.1: OOP w C# — klasy, właściwości (`init`, `required`), enkapsulacja i kompozycja ponad dziedziczeniem**
   - Modyfikatory dostępu (`public`, `private`, `protected`, `internal`, `file`), właściwości auto-implementowane, modyfikatory `required` i `init`, konstruktory podstawowe (*Primary Constructors* — gdzie pasują, a gdzie szkodzą w encjach).
   - Ochrona niezmienników w modelu domenowym (np. kampania nie może przejść w stan `Active` bez zdefiniowanego budżetu i segmentu docelowego).
2. **Lekcja 2.2: Abstrakcja i polimorfizm — Interfaces vs Abstract Classes, Default Interface Methods**
   - Różnice semantyczne i architektoniczne między interfejsem (kontrakt zachowania) a klasą abstrakcyjną (wspólny stan i szkielet algorytmu — wzorzec *Template Method*), w kontraście do klas bazowych z czystymi metodami wirtualnymi w C++ i `abc.ABC` w Pythonie.
3. **Lekcja 2.3: Zasady SOLID w prawdziwym kodzie biznesowym (refaktoryzacja od problemu do wzorca)**
   - Analiza klasy „boga” obsługującej wysyłkę kampanii i krokowa refaktoryzacja przez **SRP**, **OCP** (wzorzec Strategii dla kanałów E-mail/SMS/Push), **LSP** (pułapki błędnego dziedziczenia), **ISP** (wąskie interfejsy) oraz **DIP** (odwrócenie zależności pod przyszłe testy i DI).
4. **Lekcja 2.4: Typy generyczne (`Generics`), ograniczenia (`where`), kowariancja i kontrawariancja (`in`/`out`)**
   - Czym generyki w .NET (rozwiązywane w runtime przez CLR z zachowaniem typów) różnią się od szablonów C++ (`templates` rozwijanych podczas kompilacji) i `TypeVar` w Pythonie.
   - Ograniczenia typów (`where T : class, IEntity, new()`), generyczne repozytoria/specyfikacje oraz wariancja w `IEnumerable<out T>` i `IComparer<in T>`.
5. **Lekcja 2.5: Delegaty, wyrażenia lambda, `Event` i `EventHandler<T>` w architekturze zdarzeniowej**
   - Wskaźniki na funkcje w wydaniu obiektowym: `Delegate`, wbudowane `Func<...>`, `Action<...>`, `Predicate<T>`, domknięcia (*closures*) i pułapka przechwywania zmiennych w pętlach.
   - Słowo kluczowe `event`, wzorzec publikacja–subskrypcja wewnątrz procesu oraz ryzyko wycieków pamięci przy nieodpiętych subskrybentach (`-=`).
6. **Lekcja 2.6: LINQ od podszewki — Deferred vs Immediate Execution, `IEnumerable<T>` vs `IQueryable<T>`, agregacje**
   - Jak działa `IEnumerable<T>`, `IEnumerator<T>` i `yield return` (analogia do generatorów `yield` w Pythonie).
   - Operatory projekcji (`Select`, `SelectMany`), filtrowania (`Where`), złączeń (`Join`, `GroupJoin`), grupowania (`GroupBy`), agregacji i partycjonowania (`Chunk`, `Take`, `Skip`).
   - Pułapka wielokrotnej enumeracji (*Multiple Enumeration*) i różnica między wykonywaniem w pamięci (`IEnumerable<T>`) a drzewami wyrażeń (`Expression<Func<...>>` / `IQueryable<T>`).

- **Projekt cząstkowy (CampaignForge — Etap 2):** Utworzenie projektu `CampaignForge.Domain`: bogate encje `Customer`, `Consent`, `Segment`, `Campaign`, wzorzec *Specification* oparty na generykach i LINQ do filtrowania klientów wg dynamicznych kryteriów oraz zdarzenia domenowe informujące o zmianie statusu kampanii.
- **Egzamin Modułu 2:**
  - *Test:* 15 pytań (SOLID, `interface` vs `abstract class`, wariancja, domknięcia, *Deferred Execution* w LINQ).
  - *Zadanie bez gotowca:* Zaprojektowanie i zaimplementowanie rozszerzalnego silnika reguł kwalifikacji klientów i wyliczania budżetu kampanii bez modyfikacji istniejących klas przy dodawaniu nowej reguły (OCP).
  - *Fokus Code Review:* Prawdziwa enkapsulacja (brak publicznych setterów łamiących stan obiektu), przestrzeganie SOLID, brak wielokrotnej enumeracji LINQ.

---

## Moduł 3: Asynchroniczność, DI, Konfiguracja, Logowanie i Architektura

- **Wymagania wstępne:** Moduł 2.
- **Budżet czasu:** **22h** (6h teoria, 9h ćwiczenia, 4h projekt cząstkowy, 3h egzamin i Code Review).
- **Technologie:** `async`/`await`, `Task`, `ValueTask`, `CancellationToken`, `Channel<T>`, `Microsoft.Extensions.Hosting`, `Microsoft.Extensions.DependencyInjection`, `IConfiguration` (Options Pattern + User Secrets), `ILogger<T>`, **Serilog**, **Mapperly** (i porównanie z AutoMapper), własny lekki Mediator (i porównanie z MediatR).
- **Cele kształcenia:**
  - Dogłębne rozumienie maszyny stanów `async/await` i puli wątków (`ThreadPool`), unikanie deadlocków i wycieków zadań.
  - Swobodne operowanie cyklem życia usług w kontenerze Dependency Injection (`Transient`, `Scoped`, `Singleton`).
  - Konfigurowanie aplikacji zgodnie ze standardem 12-Factor App (bez haseł w kodzie i repozytorium) oraz wdrożenie logowania strukturalnego w Serilog.
  - Podział solucji na przejrzyste warstwy architektoniczne i świadoma ocena bibliotek mapujących oraz mediatorów.

### Zakres poszczególnych lekcji (Moduł 3)

1. **Lekcja 3.1: Asynchroniczność (`async`/`await`), `Task`, `ValueTask` i maszyna stanów (kontrast z Pythonem i C++)**
   - I/O-bound vs CPU-bound, rola `ThreadPool` w .NET vs jednowątkowa pętla `asyncio` w Pythonie.
   - Dlaczego `async void` jest błędem krytycznym, czym grozi blokowanie przez `.Result` / `.Wait()` oraz kiedy stosować `ValueTask<T>`.
2. **Lekcja 3.2: Anulowanie i współbieżność — `CancellationToken`, `Task.WhenAll`, `SemaphoreSlim`, `Channel<T>`**
   - Kooperatywne anulowanie operacji przez `CancellationTokenSource` i propagacja tokenu w głąb wywołań.
   - Kontrolowane zrównoleglanie (`Task.WhenAll`, `Parallel.ForEachAsync`), synchronizacja sekcji krytycznych (`SemaphoreSlim`) i wydajne kolejki producent–konsument w pamięci (`System.Threading.Channels`).
3. **Lekcja 3.3: Dependency Injection — kontener IoC, `Transient`/`Scoped`/`Singleton` i pułapka Captive Dependency**
   - Wbudowany kontener `IServiceCollection` / `IServiceProvider`, rejestracja interfejsów, fabryk i serwisów kluczowanych (*Keyed Services*).
   - Czym jest *Captive Dependency* (wstrzyknięcie serwisu `Scoped` do `Singletona` — klasyczny błąd powodujący błędy współbieżności na produkcji) i jak automatyczna walidacja zakresu (`ValidateScopes`) go wykrywa.
4. **Lekcja 3.4: Konfiguracja aplikacji (`IConfiguration`, Options Pattern, User Secrets, zmienne środowiskowe)**
   - Hierarchia źródeł konfiguracji (`appsettings.json`, `appsettings.Development.json`, User Secrets, zmienne środowiskowe, argumenty CLI).
   - Silnie typowana konfiguracja z walidacją przy starcie (`IOptions<T>`, `IOptionsSnapshot<T>`, `IOptionsMonitor<T>`, `ValidateOnStart()`).
5. **Lekcja 3.5: Logowanie strukturalne — `ILogger<T>`, `LoggerMessage` source generator i Serilog**
   - Dlaczego interpolacja stringów w logach (`$"User {id}"`) psuje logowanie strukturalne i obciąża pamięć; użycie szablonów wiadomości (`"User {UserId}"`).
   - Konfiguracja **Serilog**: wzbogacanie kontekstu (`Enrichers`, `CorrelationId`), sinki (konsola, pliki rotowane) oraz maskowanie wrażliwych danych osobowych (PII) przed zapisem do logów.
6. **Lekcja 3.6: Architektura aplikacji (.NET Layered, Clean, Vertical Slice) oraz dylematy Mapperly/AutoMapper i MediatR**
   - Porównanie Architektury Warstwowej, Clean Architecture (Ports & Adapters) oraz Vertical Slice Architecture — kierunek zależności między projektami `.csproj`.
   - **Świadome decyzje technologiczne (stan na 2026):** dlaczego **AutoMapper (v15+)** i **MediatR (v13+)** przeszły na licencje komercyjne, jak pisać szybkie mapowanie w czasie kompilacji przy użyciu **Mapperly** (lub czystych metod rozszerzających) i jak w 50 liniach zbudować własny czytelny dispatcher Use Case'ów / Command Handlerów (poznając jednocześnie składnię AutoMapper/MediatR na potrzeby pracy z kodem legacy).

- **Projekt cząstkowy (CampaignForge — Etap 3):** Rozbudowa solucji o warstwę `CampaignForge.Application` (przypadki użycia, interfejsy repozytoriów, mapowanie DTO), konfigurację Generic Host z DI, walidowanymi opcjami, Serilogiem oraz asynchronicznym potokiem `Channel<T>` przetwarzającym wsadowy import syntetycznych klientów z obsługą `CancellationToken`.
- **Egzamin Modułu 3:**
  - *Test:* 15 pytań (`async/await`, `CancellationToken`, cykle życia DI, Options Pattern, logowanie strukturalne, kierunek zależności w Clean Architecture).
  - *Zadanie bez gotowca:* Implementacja wielozadaniowego procesora paczek danych z limitem współbieżności, bezpiecznym wyłączaniem (*graceful shutdown*), DI i strukturalnym logowaniem błędów.
  - *Fokus Code Review:* Poprawne przekazywanie `CancellationToken`, brak `Captive Dependency`, brak zahardkodowanych ustawień, poprawne użycie logowania strukturalnego.

---

## Moduł 4: ASP.NET Core — REST API, Minimal APIs, Razor Pages, MVC i Walidacja

- **Wymagania wstępne:** Moduł 3.
- **Budżet czasu:** **28h** (7h teoria, 13h ćwiczenia, 5h projekt cząstkowy, 3h egzamin i Code Review).
- **Technologie:** **ASP.NET Core 10**, Kestrel, HTTP/HTTPS, REST, Middleware, Routing, **Controllers**, **Minimal APIs**, Model Binding, DTO, **FluentValidation**, Filters, **`Microsoft.AspNetCore.OpenApi` + `Scalar.AspNetCore`** (oraz porównawczo Swagger/Swashbuckle), **Razor Pages**, **ASP.NET Core MVC**.
- **Cele kształcenia:**
  - Zrozumienie całego cyklu życia żądania HTTP w ASP.NET Core od gniazda serwera Kestrel przez potok Middleware po serializację odpowiedzi.
  - Projektowanie czystych, przewidywalnych i dobrze udokumentowanych interfejsów REST API zgodnie ze standardami HTTP i RFC 9457 (`ProblemDetails`).
  - Praktyczna umiejętność budowania aplikacji w **4 stylach ASP.NET Core** (Controllers Web API, Minimal APIs, Razor Pages, MVC) i trafnego wyboru właściwego modelu do problemu biznesowego bez uciekania się do ciężkich frameworków JS.

### Zakres poszczególnych lekcji (Moduł 4)

1. **Lekcja 4.1: Architektura HTTP/HTTPS, serwer Kestrel i potok żądań (Middleware Pipeline)**
   - Anatomia żądania i odpowiedzi HTTP (nagłówki, metody, idempotentność, kody 2xx/3xx/4xx/5xx, TLS/HTTPS).
   - Jak działa potok `app.Use...` (kolejność middleware ma kluczowe znaczenie!), pisanie własnego middleware (np. pomiar czasu żądania + globalny `IExceptionHandler`).
2. **Lekcja 4.2: Projektowanie REST API — zasoby, metody HTTP, kody statusu i `ProblemDetails` (RFC 9457)**
   - Dobre praktyki nazewnictwa endpointów, stronicowanie (*pagination* offsetowe i kursorowe), sortowanie, filtrowanie, wersjonowanie API oraz ustandaryzowane odpowiedzi błędów `ProblemDetails`.
3. **Lekcja 4.3: Controllers Web API — Routing, Model Binding, `ApiController` i Action Results**
   - Atrybuty `[ApiController]`, `[Route]`, `[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromHeader]`, zwracanie `ActionResult<T>` i negocjacja treści.
4. **Lekcja 4.4: Minimal APIs w .NET 10 — `TypedResults`, `RouteGroupBuilder`, Endpoint Filters**
   - Budowa szybkich, zwięzłych endpointów z pełnym bezpieczeństwem typów (`Results<Ok<CampaignDto>, NotFound, ValidationProblem>`), grupowanie tras (`MapGroup`) i porównanie narzutu względem kontrolerów.
5. **Lekcja 4.5: DTO, walidacja danych (Data Annotations vs FluentValidation) i Filtry ASP.NET Core**
   - Dlaczego nigdy nie wystawiamy encji domenowych ani bazodanowych bezpośrednio w API (*Over-posting / Mass Assignment*).
   - Zaawansowane reguły walidacji wejścia w **FluentValidation**, integracja ze standardowym `ValidationProblemDetails` oraz filtry akcji/endpointów (`IAsyncActionFilter`, `IEndpointFilter`).
6. **Lekcja 4.6: Dokumentacja kontraktu — natywny OpenAPI 3.1 + Scalar (oraz jak czytać starsze konfiguracje Swagger/Swashbuckle)**
   - Dlaczego od .NET 9/10 Microsoft zastąpił domyślny pakiet `Swashbuckle.AspNetCore` oficjalnym generatorem **`Microsoft.AspNetCore.OpenApi`**.
   - Interaktywne testowanie i dokumentowanie endpointów w nowoczesnym UI **`Scalar.AspNetCore`** oraz w plikach `.http`, wraz z omówieniem jak utrzymywać starsze projekty oparte o `UseSwaggerUI()`.
7. **Lekcja 4.7: Server-Side Rendering bez ciężkiego JS — Razor Pages (PageModel, Tag Helpers, formularze)**
   - Model zorientowany na strony (`OnGetAsync`, `OnPostAsync`), bezpieczne bindowanie formularzy HTML (`asp-for`), walidacja po stronie serwera, częściowe widoki (*Partials*) i estetyczny układ w czystym HTML/CSS.
8. **Lekcja 4.8: ASP.NET Core MVC i kryteria wyboru architektury webowej (Web API vs Minimal API vs Razor Pages vs MVC)**
   - Wzorzec Model–View–Controller (`Controller` + `View` + `ViewModel`), różnice organizacyjne wobec Razor Pages.
   - **Matryca decyzyjna architekta:** kiedy wybrać Minimal APIs, kiedy Controllers Web API, kiedy Razor Pages, a kiedy pełne MVC.

- **Projekt cząstkowy (CampaignForge — Etap 4):** Stworzenie projektu `CampaignForge.Api` (endpointy REST dla klientów, segmentów i kampanii, `FluentValidation`, globalny `IExceptionHandler` + `ProblemDetails`, dokumentacja `OpenAPI 3.1 + Scalar`) oraz lekkiego panelu operacyjnego `CampaignForge.Web` w **Razor Pages** (HTML/CSS) prezentującego listę kampanii i formularz tworzenia nowego segmentu.
- **Egzamin Modułu 4:**
  - *Test:* 20 pytań (kolejność Middleware, semantyka HTTP/REST, Model Binding, różnice Minimal API vs Controllers vs Razor Pages vs MVC, OpenAPI).
  - *Zadanie bez gotowca:* Zaprojektowanie i zakodowanie kompletnego modułu REST API + widoku SSR z pełną walidacją FluentValidation, stronicowaniem i obsługą błędów RFC 9457.
  - *Fokus Code Review:* Czystość kontraktów DTO, poprawne kody HTTP, spójny format błędów `ProblemDetails`, właściwy dobór stylu endpointów.

---

## Moduł 5: Bazy Danych — SQL Server, SSMS, EF Core 10, Dapper i PostgreSQL

- **Wymagania wstępne:** Moduł 3 (zalecany również Moduł 4 dla spięcia z API).
- **Budżet czasu:** **30h** (7h teoria, 14h praktyka z SQL/EF Core/Dapper, 6h projekt cząstkowy, 3h egzamin i Code Review).
- **Technologie:** **Microsoft SQL Server 2022/2025**, **SSMS** / narzędzia SQL CLI, **T-SQL**, **Entity Framework Core 10**, LINQ to Entities, Migrations, Transactions, Indexes, Query Execution Plans, **Dapper**, **PostgreSQL (`Npgsql`)**.
- **Cele kształcenia:**
  - Łączenie praktycznej wiedzy SQL (znanej Ci z wcześniejszej nauki oraz pracy z SSMS / Teradatą) z warstwą dostępu do danych w .NET.
  - Świadome modelowanie relacji, migracji i transakcji w **EF Core 10** bez typowych pułapek wydajnościowych ORM-ów.
  - Diagnozowanie wolnych zapytań poprzez analizę **Query Execution Plans** w SSMS i dobór właściwych indeksów.
  - Stosowanie podejścia hybrydowego: **EF Core** do zapisu bogatej domeny (komendy) oraz **Dapper** do ultra-szybkich zapytań analitycznych i raportowych (odczyty), a także rozumienie różnic między SQL Server a **PostgreSQL**.

### Zakres poszczególnych lekcji (Moduł 5)

1. **Lekcja 5.1: SQL Server, SSMS i zaawansowany T-SQL (CTEs, funkcje okna, `MERGE`, porównanie z Teradatą)**
   - Uruchomienie SQL Server (lokalnie / w kontenerze Linuxowym) i praca w SSMS.
   - Zaawansowany T-SQL w analityce klientów: wyrażenia tablicowe CTE, funkcje okna (`ROW_NUMBER()`, `RANK()`, `SUM() OVER (PARTITION BY ...)`), instrukcja `MERGE`, widoki i różnice dialektu T-SQL względem ANSI SQL / Teradata SQL.
2. **Lekcja 5.2: Entity Framework Core 10 — `DbContext`, Fluent API (`IEntityTypeConfiguration<T>`) i relacje**
   - Cykl życia `DbContext` (`Scoped`!), oddzielna konfiguracja mapowań w klasach `IEntityTypeConfiguration<T>` (zamiast zaśmiecania domeny atrybutami bazodanowymi).
   - Modelowanie relacji 1:1, 1:N, N:M, typów złożonych (*Complex Types* / *Owned Entities* dla Value Objects) oraz konwerterów wartości.
3. **Lekcja 5.3: Migracje schematu bazy — code-first, migracje zespołowe, skrypty SQL i seedowanie danych**
   - `dotnet ef migrations add`, przeglądanie wygenerowanego kodu migracji zanim trafi na bazę, rozwiązywanie konfliktów migracji w Git.
   - Dlaczego na produkcji nie wywołujemy ślepo `Database.Migrate()` przy starcie wielu instancji — generowanie idempotentnych skryptów SQL (`migrations script --idempotent`) oraz EF Migration Bundles.
4. **Lekcja 5.4: LINQ to Entities pod maską — tłumaczenie na SQL, Change Tracker, `AsNoTracking()`, problem N+1**
   - Jak EF Core tłumaczy drzewa wyrażeń `IQueryable<T>` na T-SQL i jak katastrofalnym błędem jest przedwczesne wywołanie `.ToList()` (pobranie miliona rekordów z bazy do pamięci aplikacji!).
   - Śledzenie zmian (*Change Tracker*), `AsNoTracking()` dla zapytań odczytowych, unikanie problemu **N+1** (`Include`, projekcje `.Select()` bezpośrednio do DTO, *Split Queries* vs *Cartesian Explosion*).
5. **Lekcja 5.5: Transakcje, poziomy izolacji (Read Committed, Snapshot), współbieżność optymistyczna (`RowVersion`)**
   - Domyślna transakcyjność `SaveChangesAsync()`, jawne transakcje wielooperacyjne (`BeginTransactionAsync`), wzorzec *Unit of Work*.
   - Poziomy izolacji w SQL Server (`Read Committed`, `Read Committed Snapshot Isolation — RCSI`, `Serializable`), zakleszczenia (*deadlocks*) oraz ochrona przed nadpisaniem zmian innego użytkownika przy użyciu `RowVersion` (`DbUpdateConcurrencyException`).
6. **Lekcja 5.6: Wydajność SQL Server — indeksy (Clustered/Non-Clustered/Covering) i analiza Query Execution Plans w SSMS**
   - Architektura B-drzew w SQL Server: indeks klastrowany vs nieklastrowany, kolumny dołączone (`INCLUDE`), indeksy filtrowane.
   - Czytanie rzeczywistych planów wykonania (*Actual Execution Plan*) w SSMS: *Table/Index Scan* vs *Index Seek*, kosztowny *Key Lookup*, statystyki I/O (`SET STATISTICS IO, TIME ON`) i optymalizacja zapytań generowanych przez EF Core.
7. **Lekcja 5.7: Dapper jako micro-ORM — szybkie zapytania raportowe, procedury składowane, hybryda EF Core + Dapper**
   - Parametryzowane zapytania w **Dapper** (`QueryAsync`, `QueryMultipleAsync`), współdzielenie połączenia i transakcji między EF Core a Dapperem.
   - Kiedy czysty T-SQL w Dapperze wygrywa z EF Core (agregacje segmentów na setkach tysięcy wierszy, dashboardy analityczne).
8. **Lekcja 5.8: PostgreSQL jako alternatywny silnik — różnice wobec T-SQL, typy `jsonb` i obsługa wielobazowości**
   - Uruchomienie **PostgreSQL** ze sterownikiem `Npgsql.EntityFrameworkCore.PostgreSQL`: różnice w wielkości liter identyfikatorów, typach dat (`timestamptz`), indeksowaniu kolumn `jsonb`, współbieżności MVCC (`xmin`) i składni `ON CONFLICT`.

- **Projekt cząstkowy (CampaignForge — Etap 5):** Budowa warstwy `CampaignForge.Infrastructure`: pełne mapowanie EF Core 10 do SQL Server, migracje, transakcyjna obsługa zapisu kampanii i zgód klientów z `RowVersion`, indeksy pod wyszukiwanie segmentów (zweryfikowane planem wykonania) oraz szybkie zapytania agregujące statystyki kampanii napisane w **Dapperze**.
- **Egzamin Modułu 5:**
  - *Test:* 20 pytań (T-SQL funkcje okna, `IQueryable` vs `IEnumerable`, Change Tracker, N+1, poziomy izolacji, indeksy i Execution Plans, EF Core vs Dapper, różnice Postgres vs SQL Server).
  - *Zadanie bez gotowca:* Zdiagnozowanie i zoptymalizowanie celowo spowolnionego modułu raportowo-transakcyjnego (usunięcie błędu N+1, korekta indeksów na bazie planu zapytania, naprawa wyścigu współbieżności i przepisanie ciężkiego raportu na Dappera).
  - *Fokus Code Review:* Brak wycieków encji poza warstwę danych, brak ładowania całych tabel do RAM, właściwe indeksy, poprawna obsługa transakcji i brak sklejania stringów SQL.

---

## Moduł 6: Testowanie, Jakość Kodu, Refaktoryzacja, Debugowanie i Profilowanie

- **Wymagania wstępne:** Moduł 4 i Moduł 5.
- **Budżet czasu:** **22h** (5h teoria, 10h praktyka pisania testów i profilowania, 4h projekt cząstkowy, 3h egzamin i Code Review).
- **Technologie:** **xUnit**, **NSubstitute** (oraz przegląd **Moq**), `WebApplicationFactory<TEntryPoint>`, **Testcontainers for .NET** (SQL Server), `FluentValidation.TestHelper`, analizatory Roslyn, `.editorconfig`, narzędzia debuggera, `dotnet-counters`, `dotnet-trace`, `BenchmarkDotNet`.
- **Cele kształcenia:**
  - Budowanie siatki bezpieczeństwa z testów jednostkowych i integracyjnych, które testują zachowanie biznesowe, a nie szczegóły implementacji.
  - Testowanie całego API oraz zapytań SQL/EF Core/Dapper na prawdziwym kontenerze SQL Server przy użyciu **Testcontainers**.
  - Samodzielne prowadzenie rygorystycznego Code Review, bezpieczna refaktoryzacja kodu zastanego oraz diagnozowanie problemów CPU/RAM profilerem.

### Zakres poszczególnych lekcji (Moduł 6)

1. **Lekcja 6.1: Testy jednostkowe z xUnit — wzorzec AAA, `[Fact]`, `[Theory]`, testowanie reguł brzegowych**
   - Piramida i trofeum testów, nazewnictwo metod testowych, parametryzacja testów (`[InlineData]`, `[MemberData]`), abstrakcja czasu (`TimeProvider` w .NET 8/10 zamiast statycznego `DateTime.UtcNow`).
2. **Lekcja 6.2: Izolacja zależności — Test Doubles i NSubstitute (wraz z rozpoznawaniem składni Moq)**
   - Różnica między *Stub*, *Fake* i *Mock*; kiedy mockować (zewnętrzne bramki HTTP, wysyłka e-maili), a kiedy mockowanie szkodzi (*over-mocking* prowadzący do kruchych testów).
   - Praktyka w **NSubstitute** (czysta składnia i standard OSS) oraz porównanie z historycznie popularnym **Moq**, abyś swobodnie czytał testy w starszych repozytoriach.
3. **Lekcja 6.3: Testy integracyjne API i baz danych — `WebApplicationFactory` + Testcontainers (dlaczego unikamy `EF InMemory`)**
   - Dlaczego `Microsoft.EntityFrameworkCore.InMemory` daje fałszywe poczucie bezpieczeństwa (ignoruje klucze obce, transakcje i surowy T-SQL Dappera).
   - Automatyczne podnoszenie czystego kontenera SQL Server na czas testów z **Testcontainers**, uruchamianie migracji, wykonywanie pełnych żądań HTTP przez `HttpClient` z `WebApplicationFactory` i czyszczenie stanu między testami (`Respawn`).
4. **Lekcja 6.4: Testowanie walidatorów, kontraktów API i reguł architektury**
   - Testowanie reguł **FluentValidation** (`TestValidate`), weryfikacja odpowiedzi `ProblemDetails` oraz automatyczne testy architektury sprawdzające, czy warstwa `Domain` nie referencjuje przypadkiem `Infrastructure`.
5. **Lekcja 6.5: Refaktoryzacja, Code Review, konwencje `.editorconfig` i analizatory statyczne Roslyn**
   - Rozpoznawanie *Code Smells* (Long Method, Primitive Obsession, Feature Envy, God Class), techniki bezpiecznej refaktoryzacji pod osłoną testów.
   - Wymuszanie standardów jakości już przy kompilacji (`TreatWarningsAsErrors`, `.editorconfig`, Roslyn Analyzers) oraz warsztat przeprowadzania Code Review na Pull Requeście.
6. **Lekcja 6.6: Debugowanie zaawansowane i profilowanie wydajności/pamięci (`dotnet-counters`, `dotnet-trace`, `BenchmarkDotNet`)**
   - Warunkowe breakpointy, analiza stosu zadań asynchronicznych (*Parallel Stacks / Tasks*), diagnozowanie wysokiego zużycia CPU, presji na Garbage Collector i wycieków pamięci oraz mikro-benchmarking krytycznych metod w `BenchmarkDotNet`.

- **Projekt cząstkowy (CampaignForge — Etap 6):** Dodanie projektów `CampaignForge.UnitTests` (testy domeny, silnika segmentacji i walidatorów) oraz `CampaignForge.IntegrationTests` (pełne testy endpointów REST API na prawdziwym SQL Serverze w Testcontainers), a także wspólnego pliku `.editorconfig` i analizatorów jakości w `Directory.Build.props`.
- **Egzamin Modułu 6:**
  - *Test:* 15 pytań (xUnit, Mock vs Stub, pułapki `EF InMemory`, Testcontainers, interpretacja metryk GC/alokacji).
  - *Zadanie bez gotowca:* Otrzymujesz celowo źle napisany, nieprzetestowany moduł rozliczania kampanii z ukrytymi błędami brzegowymi i wyciekiem pamięci — Twoim zadaniem jest dopisanie testów karakterystycznych, zdiagnozowanie błędów, zrefaktoryzowanie kodu i udowodnienie poprawy testami integracyjnymi.
  - *Fokus Code Review:* Jakość i czytelność testów (brak fałszywie zielonych asercji), sensowne granice mockowania, czysty zrefaktoryzowany kod.

---

## Moduł 7: Bezpieczeństwo Aplikacji — Identity, JWT, OAuth 2.0/OIDC i OWASP Top 10

- **Wymagania wstępne:** Moduł 4 i Moduł 5 (zalecany Moduł 6 do pisania testów bezpieczeństwa).
- **Budżet czasu:** **26h** (7h teoria bezpieczeństwa, 12h implementacja i ćwiczenia ofensywno-defensywne, 4h projekt cząstkowy, 3h egzamin i Code Review).
- **Technologie:** **ASP.NET Core Identity**, **JWT (JSON Web Tokens)**, Cookies Auth, **OAuth 2.0**, **OpenID Connect (OIDC)**, Role, Claims, Policy-Based Authorization, Password Hashing (`IPasswordHasher<T>` / PBKDF2 / Argon2id), Secrets Management, Data Protection API, **OWASP Top 10**, **CORS**, **Rate Limiting** (`Microsoft.AspNetCore.RateLimiting`).
- **Cele kształcenia:**
  - Wyraźne rozróżnianie uwierzytelniania (*Kim jesteś?*) od autoryzacji (*Co wolno Ci zrobić?*) oraz dobór mechanizmu sesji (Cookies dla SSR vs JWT/Bearer dla API i klientów zewnętrznych).
  - Poprawna implementacja ról, oświadczeń (*Claims*), polityk autoryzacyjnych i przepływów OAuth 2.0 / OIDC bez pisania własnej, dziurawej kryptografii.
  - Praktyczna umiejętność wykrycia w kodzie i zablokowania podatności z listy **OWASP Top 10** (SQLi, XSS, CSRF, SSRF, Broken Access Control / IDOR, błędny CORS, brak Rate Limitingu, wyciek PII).

### Zakres poszczególnych lekcji (Moduł 7)

1. **Lekcja 7.1: Fundamenty AuthN/AuthZ, bezpieczne hashowanie haseł (`Argon2id`/`PBKDF2`) i Secrets Management**
   - Dlaczego zwykłe `SHA-256` lub szyfrowanie odwracalne dla haseł to katastrofa; rola soli (*salt*), współczynnika pracy (*work factor*) i algorytmów PBKDF2 / Argon2id.
   - Zarządzanie sekretami na każdym etapie: User Secrets lokalnie, zmienne środowiskowe w kontenerach, menedżery sekretów (Azure Key Vault) na produkcji + rotacja kluczy.
2. **Lekcja 7.2: ASP.NET Core Identity i Cookies Auth — cykl życia sesji, lockout, ochrona konta**
   - Architektura `UserManager<T>`, `SignInManager<T>`, tabele Identity w EF Core, polityki haseł, blokada po nieudanych próbach (*Account Lockout*), flagi ciasteczek `HttpOnly`, `Secure`, `SameSite=Strict/Lax`.
3. **Lekcja 7.3: JWT dla REST API — podpisywanie, walidacja tokenów, Refresh Tokens i unieważnianie**
   - Anatomia tokenu JWT (`Header.Payload.Signature`), dlaczego payload JWT **nie jest zaszyfrowany** (tylko podpisany!), walidacja `iss`, `aud`, `exp` i klucza podpisującego.
   - Krótkotrwałe Access Tokeny + bezpieczna rotacja Refresh Tokenów z wykrywaniem kradzieży tokenu.
4. **Lekcja 7.4: Role, Claims i Policy-Based Authorization — autoryzacja zasobowa (`IAuthorizationHandler`)**
   - Od prostego `[Authorize(Roles = "Admin")]` do deklaratywnych polityk opartych o `Claims` oraz autoryzacji na poziomie konkretnego zasobu (ochrona przed **IDOR / Broken Object Level Authorization** — sprawdzenie czy dany marketer ma prawo edytować tę konkretną kampanię).
5. **Lekcja 7.5: OAuth 2.0 i OpenID Connect (OIDC) — Authorization Code + PKCE, Client Credentials, zewnętrzne IdP**
   - Zrozumienie ról: Resource Owner, Client, Authorization Server, Resource Server; dlaczego *Implicit Flow* jest przestarzały, jak działa *Authorization Code + PKCE* dla użytkowników oraz *Client Credentials* w komunikacji usługa-do-usługi.
6. **Lekcja 7.6: OWASP Top 10 w .NET (cz. 1) — SQL Injection, XSS/CSP, CSRF, Mass Assignment**
   - **SQL Injection:** kiedy EF Core i Dapper są bezpieczne, a jak jeden nieostrożny `FromSqlRaw($"...")` lub dynamiczny `ORDER BY` w Dapperze otwiera bazę na atak.
   - **XSS i Content Security Policy (CSP):** automatyczne kodowanie w Razor, niebezpieczeństwo `@Html.Raw()`, nagłówki bezpieczeństwa (`CSP`, `X-Content-Type-Options`, `HSTS`).
   - **CSRF:** tokeny Antiforgery w Razor Pages / MVC oraz ochrona przed **Mass Assignment** przez ścisłe DTO.
7. **Lekcja 7.7: OWASP Top 10 w .NET (cz. 2) — SSRF, CORS, Rate Limiting, ochrona danych PII i audyt bezpieczeństwa**
   - **SSRF:** walidacja zewnętrznych adresów URL i blokowanie dostępu do adresów prywatnych / metadanych chmurowych (`169.254.169.254`).
   - **CORS:** czym naprawdę jest *Same-Origin Policy* i dlaczego `AllowAnyOrigin()` w połączeniu z poświadczeniami to luka; konfiguracja wbudowanego **Rate Limitingu** (Fixed/Sliding Window, Token Bucket) oraz bezpieczne obchodzenie się z danymi osobowymi (szyfrowanie, pseudonimizacja, dziennik audytowy).

- **Projekt cząstkowy (CampaignForge — Etap 7):** Zabezpieczenie `CampaignForge`: integracja ASP.NET Core Identity, uwierzytelnianie Cookie dla panelu Razor Pages (z ochroną CSRF) oraz JWT z Refresh Tokenami dla REST API; wprowadzenie ról (`Admin`, `CampaignManager`, `Analyst`) i polityk zasobowych, Rate Limitingu na endpointach logowania i importu, tabeli `AuditLogs` oraz testów integracyjnych sprawdzających scenariusze `401 Unauthorized` i `403 Forbidden`.
- **Egzamin Modułu 7:**
  - *Test:* 20 pytań (hashowanie haseł, struktura i pułapki JWT, OAuth 2.0 vs OIDC, wektory ataków OWASP Top 10 i mechanizmy obronne w ASP.NET Core).
  - *Zadanie bez gotowca:* Otrzymujesz podatne mini-API zawierające 7 celowo zaszytych luk bezpieczeństwa (m.in. IDOR, SQLi w dynamicznym filtrze, SSRF, błędną walidację JWT, wyciek sekretu i brak limitu prób) — musisz przeprowadzić audyt, udokumentować luki, załatać je i pokryć testami regresyjnymi.
  - *Fokus Code Review:* Brak własnych „wynalazków” kryptograficznych, szczelna autoryzacja zasobowa, poprawne parametry walidacji tokenów, brak wycieków PII w logach i odpowiedziach błędów.

---

## Moduł 8: Zadania w Tle, Cache (Redis), Odporność (Polly), SignalR i Obserwowalność

- **Wymagania wstępne:** Moduł 6 i Moduł 7.
- **Budżet czasu:** **18h** (4h teoria, 8h ćwiczenia, 4h projekt cząstkowy, 2h egzamin i Code Review).
- **Technologie:** `IHostedService` / `BackgroundService`, **Hangfire**, **Redis**, **`HybridCache`** (.NET 9/10), **Polly v8** (`Microsoft.Extensions.Http.Resilience`), **SignalR**, **OpenTelemetry** (Traces, Metrics, Logs), ASP.NET Core Health Checks, wprowadzenie do **Elasticsearch / OpenSearch**.
- **Cele kształcenia:**
  - Wyprowadzanie ciężkich i cyklicznych operacji poza wątek żądania HTTP przy użyciu `BackgroundService` oraz trwałych zadań **Hangfire**.
  - Przyspieszanie odczytów i odciążanie bazy SQL poprzez cache w pamięci i rozproszony **Redis** z ochroną przed *Cache Stampede* (`HybridCache`).
  - Budowanie odporności na chwilowe awarie sieci i usług zewnętrznych (**Polly v8**), przesyłanie powiadomień w czasie rzeczywistym (**SignalR**) oraz zbieranie pełnej telemetrii (**OpenTelemetry**).

### Zakres poszczególnych lekcji (Moduł 8)

1. **Lekcja 8.1: Zadania w tle — `IHostedService`/`BackgroundService` vs Hangfire (cron, kolejki, trwałość)**
   - Jak poprawnie rozwiązywać zależności `Scoped` (`DbContext`) wewnątrz `BackgroundService` przez `IServiceScopeFactory`.
   - Dlaczego zwykły `BackgroundService` traci zadania w pamięci przy restarcie procesu i kiedy zastąpić go **Hangfire** (zadania *Fire-and-forget*, *Delayed*, cykliczne *Recurring/Cron*, automatyczne ponowienia i zabezpieczony Dashboard).
2. **Lekcja 8.2: Caching wielopoziomowy — `IMemoryCache`, Redis (`IDistributedCache`) i `HybridCache`**
   - Strategie cachowania (*Cache-Aside*, TTL, inwalidacja przy zapisie) oraz problem *Cache Stampede* (lawiny zapytań po wygaśnięciu klucza).
   - Uruchomienie **Redis** w kontenerze i użycie nowoczesnego **`HybridCache`** łączącego ultraszybki cache L1 w RAM procesu ze współdzielonym cachem L2 w Redisie.
3. **Lekcja 8.3: Odporność na awarie — Polly v8 i `Microsoft.Extensions.Http.Resilience` (Retry, Circuit Breaker, Timeout)**
   - Dlaczego stare podejście `Microsoft.Extensions.Http.Polly` (Polly v7) jest przestarzałe; konfiguracja nowoczesnych potoków odporności w `IHttpClientFactory` (`AddStandardResilienceHandler`, *Exponential Backoff with Jitter*, *Circuit Breaker*, *Hedging*, *Timeout*) oraz wymóg idempotentności przy ponawianiu żądań.
4. **Lekcja 8.4: Komunikacja w czasie rzeczywistym — SignalR (Hubs, grupy i pasek postępu w Razor Pages)**
   - Kiedy odpytywanie (*polling*) marnuje zasoby i jak **SignalR** zestawia kanał WebSockets; silnie typowane Huby (`Hub<ICampaignClient>`), autoryzacja połączeń i prosta integracja z widokiem **Razor Pages** (kilkanaście linii prostego skryptu odbierającego postęp wysyłki kampanii na żywo, bez frameworka SPA).
5. **Lekcja 8.5: Obserwowalność — OpenTelemetry (Traces, Metrics, Logs), Health Checks oraz wprowadzenie do Elasticsearch/OpenSearch**
   - Trzy filary obserwowalności: rozproszone ślady (*Distributed Tracing* — `ActivitySource`), metryki (`Meter`) i skorelowane logi w standardzie **OpenTelemetry** (podgląd lokalny np. w Aspire Dashboard standalone / Jaeger).
   - Endpointy `/health/live` i `/health/ready` sprawdzające łączność z SQL Server i Redis oraz omówienie kiedy w organizacjach wdraża się **Elasticsearch / OpenSearch** do centralnego przeszukiwania logów i pełnotekstowego wyszukiwania.

- **Projekt cząstkowy (CampaignForge — Etap 8):** Przeniesienie przeliczania segmentów i symulacji wysyłki kampanii do trwałych zadań **Hangfire**, cachowanie statystyk dashboardu w **Redis (`HybridCache`)**, strumieniowanie postępu wykonania kampanii na żywo do panelu Razor Pages przez **SignalR** oraz dodanie pełnej instrumentacji **OpenTelemetry** i endpointów Health Checks.
- **Egzamin Modułu 8:**
  - *Test:* 15 pytań (`BackgroundService` vs Hangfire, inwalidacja cache i *Cache Stampede*, wzorce Polly v8, SignalR, OpenTelemetry Traces/Spans).
  - *Zadanie bez gotowca:* Zbudowanie odpornego modułu synchronizacji danych zewnętrznych działającego w tle, z ochroną Circuit Breaker, cachem Redis, metrykami własnymi i raportowaniem stanu przez Health Checks.
  - *Fokus Code Review:* Poprawne zarządzanie zakresami DI w tle, bezpieczna inwalidacja cache, sensowne parametry timeout/retry z jitterem, zabezpieczenie dashboardu Hangfire i Hubów SignalR.

---

## Moduł 9: Python jako Uzupełnienie .NET — FastAPI, Pandas i Integracja

- **Wymagania wstępne:** Znajomość podstaw Pythona + ukończony Moduł 4 (oraz zalecany Moduł 8 dla Polly i OpenTelemetry).
- **Budżet czasu:** **22h** (5h teoria, 10h kodowanie w Pythonie i C#, 4h projekt cząstkowy, 3h egzamin i Code Review).
- **Technologie:** **Python 3.12+**, `venv` / `uv`, `typing` (`mypy` / `ruff`), OOP w Pythonie, **Pydantic v2**, **Pandas**, **SQLAlchemy 2.0**, **FastAPI**, **HTTPX** / `requests`, **Pytest**, integracja REST `.NET 10 <-> Python`.
- **Cele kształcenia:**
  - Przejście od „skryptowego” Pythona do inżynierskiego kodu produkcyjnego: izolowane środowiska wirtualne, ścisłe adnotacje typów, walidacja kontraktów w **Pydantic v2** i testy automatyczne w **Pytest**.
  - Wykorzystanie ekosystemu analizy danych (**Pandas** + **SQLAlchemy 2.0**) do czyszczenia danych i wyliczania wskaźników marketingowych (scoring RFM klientów).
  - Wystawienie usługi analitycznej w **FastAPI** i niezawodne połączenie jej z głównym backendem **ASP.NET Core 10** przez silnie typowany klient HTTP z odpornością **Polly v8** i wspólnym identyfikatorem śledzenia OpenTelemetry (`traceparent`).

### Zakres poszczególnych lekcji (Moduł 9)

1. **Lekcja 9.1: Profesjonalny Python — `venv`/`uv`, ścisłe typowanie (`typing`, `mypy`/`ruff`) i OOP**
   - Organizacja nowoczesnego projektu Pythonowego (`pyproject.toml`, izolacja zależności w `venv`/`uv` — analogia do `.csproj` i NuGet), statyczna kontrola typów i czysta obiektowość (`@dataclass`, protokoły `Protocol` vs interfejsy C#).
2. **Lekcja 9.2: Pydantic v2 i Pandas — walidacja schematów, czyszczenie masowych plików CSV i scoring RFM**
   - Walidacja i transformacja danych wejściowych w **Pydantic v2** (`BaseModel`, `Field`, custom validators).
   - Wektoryzowane operacje w **Pandas** (bez powolnych pętli `for` po wierszach!): czyszczenie braków, normalizacja, agregacja transakcji i wyliczanie segmentacji **RFM** (*Recency, Frequency, Monetary*) na syntetycznych danych.
3. **Lekcja 9.3: SQLAlchemy 2.0 — mapowanie i bezpieczne zapytania do relacyjnej bazy danych z Pythona**
   - Nowoczesne API **SQLAlchemy 2.0** (`Mapped[...]`, `mapped_column`, `Session`, `select()`), parametryzacja chroniąca przed SQL Injection i porównanie modelu pracy z EF Core 10.
4. **Lekcja 9.4: FastAPI i HTTPX — budowa asynchronicznego mikroserwisu analitycznego i dokumentacja OpenAPI**
   - Tworzenie endpointów `async def` i `def` w **FastAPI**, wstrzykiwanie zależności (`Depends`), automatyczna generacja schematu OpenAPI, obsługa błędów i asynchroniczne wywołania zewnętrzne przez **HTTPX** (nowoczesny następca `requests` dla kodu async).
5. **Lekcja 9.5: Testowanie w Pytest — fixtures, mockowanie, testowanie endpointów FastAPI i reguł Pandas**
   - Struktura testów w **Pytest**, `@pytest.fixture`, parametryzacja `@pytest.mark.parametrize` (odpowiednik `[Theory]` z xUnit) i testowanie API przy użyciu `TestClient` / `AsyncClient`.
6. **Lekcja 9.6: Integracja .NET 10 <-> Python FastAPI — typowany `HttpClient` + Polly v8, korelacja logów i uwierzytelnianie M2M**
   - Projektowanie kontraktu między aplikacją główną ASP.NET Core a mikroserwisem Pythonowym: silnie typowany klient `HttpClient` w C#, polityki retry/timeout **Polly v8**, zabezpieczenie komunikacji wewnętrznej (klucz API / JWT M2M) oraz propagacja nagłówka W3C `traceparent`, aby jedno żądanie było widoczne od C# aż po funkcję w Pythonie.

- **Projekt cząstkowy (CampaignForge — Etap 9):** Zbudowanie serwisu `services/python-analytics` (FastAPI + Pydantic v2 + Pandas + Pytest), który przyjmuje paczki transakcji syntetycznych klientów, przeprowadza czyszczenie oraz scoring segmentów RFM i zwraca rekomendowane grupy docelowe do backendu `CampaignForge.Api` spiętego odpornym klientem HTTP.
- **Egzamin Modułu 9:**
  - *Test:* 15 pytań (`typing`/Pydantic v2, wektoryzacja w Pandas, SQLAlchemy 2.0, `async` w FastAPI, HTTPX vs `requests`, wzorce integracji `.NET <-> Python`).
  - *Zadanie bez gotowca:* Stworzenie w Pythonie mikroserwisu wykrywającego anomalie i duplikaty w importowanych listach odbiorców kampanii (z pełnym pokryciem Pytest) oraz integracja go z procesem walidacji po stronie ASP.NET Core (z obsługą niedostępności serwisu Pythonowego).
  - *Fokus Code Review:* Pełne typowanie Pythona, brak pętli tam gdzie działa wektoryzacja Pandas, rzetelne testy Pytest, bezpieczna obsługa błędów sieciowych i timeoutów po stronie .NET.

---

## Moduł 10: DevOps — Docker, Compose, Linux, Nginx i CI/CD (GitHub Actions)

- **Wymagania wstępne:** Znajomość podstaw Linuxa, Gita i Dockera + ukończone Moduły 8 i 9.
- **Budżet czasu:** **24h** (5h teoria, 11h praca z kontenerami, Linuxem, Nginx i pipeline'ami, 5h projekt cząstkowy, 3h egzamin i Code Review).
- **Technologie:** **Git & GitHub** (branch protection, PR workflow), **Docker** (multi-stage, non-root / chiseled images), **Docker Compose**, **Linux (Ubuntu Server)**, **SSH**, `ufw`, `systemd`, **Nginx** (Reverse Proxy + TLS/HTTPS), **GitHub Actions (CI/CD)**, GitHub Container Registry (**GHCR**).
- **Cele kształcenia:**
  - Tworzenie małych, szybkich i bezpiecznych obrazów Dockerowych dla .NET 10 i Pythona (bez uruchamiania procesów jako `root`).
  - Spinanie całej wielousługowej architektury jednym plikiem `docker-compose.yml` z prawidłowymi sieciami, wolumenami i sondami `healthcheck`.
  - Samodzielne przygotowanie i utwardzenie (*hardening*) serwera Linux, konfiguracja **Nginx** jako Reverse Proxy przed Kestrelem oraz budowa kompletnego potoku **CI/CD w GitHub Actions**.

### Zakres poszczególnych lekcji (Moduł 10)

1. **Lekcja 10.1: Zaawansowany Docker dla .NET 10 i Pythona — multi-stage builds, obrazy chiseled/non-root i optymalizacja warstw**
   - Jak działają warstwy obrazu i cache budowania (dlaczego kopiujemy `.csproj` i robimy `dotnet restore` przed skopiowaniem reszty kodu źródłowego), `.dockerignore`, przełączanie na użytkownika `APP_UID` (non-root) oraz ultralekkie obrazy Ubuntu Chiseled dla .NET.
2. **Lekcja 10.2: Orkiestracja w Docker Compose — sieci, wolumeny, healthchecks i lokalne środowisko CampaignForge**
   - Izolacja sieciowa (baza SQL Server i Redis niewidoczne z zewnątrz, wystawiony tylko Reverse Proxy), trwałe wolumeny danych, `depends_on` z warunkiem `service_healthy` oraz zarządzanie konfiguracją przez zmienne środowiskowe.
3. **Lekcja 10.3: Administracja Linuxem pod wdrożenia — SSH (klucze, hardening), `ufw`, uprawnienia, `systemd`, analiza logów**
   - Rozwinięcie Twoich podstaw z technikum do praktyki serwerowej: uwierzytelnianie wyłącznie kluczami Ed25519, wyłączenie logowania hasłem i na `root` w `sshd_config`, konfiguracja firewalla `ufw`, zarządzanie usługami `systemd` oraz diagnostyka (`journalctl`, `ss -tulpn`, `docker logs`, wykorzystanie dysku i RAM).
4. **Lekcja 10.4: Nginx jako Reverse Proxy — TLS/HTTPS, nagłówki `X-Forwarded-*`, obsługa WebSocket dla SignalR i kompresja**
   - Dlaczego przed Kestrelem stawiamy Reverse Proxy: terminacja SSL/TLS (certyfikaty Let's Encrypt), konfiguracja `UseForwardedHeaders()` w ASP.NET Core (aby Rate Limiting i logi widziały prawdziwe IP klienta, a nie adres kontenera Nginx!), upgrade połączeń dla SignalR oraz limity rozmiaru uploadowanych plików.
5. **Lekcja 10.5: Pipeline CI w GitHub Actions — automatyczny build, testy (xUnit + Testcontainers + Pytest), skan podatności i push do GHCR**
   - Projektowanie workflowów `.github/workflows/ci.yml`: cache pakietów NuGet i `pip`/`uv`, automatyczne uruchamianie testów jednostkowych i integracyjnych (Testcontainers działa natywnie na runnerach Ubuntu w GitHub Actions!), skanowanie `dotnet list package --vulnerable` oraz budowanie i wypychanie wersjonowanych obrazów do GHCR.
6. **Lekcja 10.6: Pipeline CD w GitHub Actions — zautomatyzowany deploy na Linuxa przez SSH, sekrety i strategia rollbacku**
   - GitHub Environments, sekrety repozytorium, bezpieczne wykonanie migracji bazy przed podmianą kontenerów, wdrożenie nowej wersji na serwer Linux, automatyczny *smoke test* endpointu `/health/ready` po wdrożeniu i szybkie wycofanie wersji (*rollback*) w razie awarii.

- **Projekt cząstkowy (CampaignForge — Etap 10):** Konteneryzacja `CampaignForge.Api`/`Web` oraz `python-analytics`, stworzenie produkcyjnego `docker-compose.yml` (Nginx + .NET + Python + SQL Server + Redis + OpenTelemetry Dashboard) oraz uruchomienie pełnego potoku **CI/CD w GitHub Actions**.
- **Egzamin Modułu 10:**
  - *Test:* 15 pytań (warstwy i bezpieczeństwo Dockera, sieci Compose, hardening SSH/Linux, Nginx + `ForwardedHeaders`, etapy CI/CD).
  - *Zadanie bez gotowca:* Naprawa błędnej konfiguracji wdrożeniowej (niedziałający za Nginxem SignalR/HTTPS, kontener działający jako root z wyciekiem sekretu w obrazie oraz wadliwy workflow GitHub Actions) i przygotowanie działającego pakietu wdrożeniowego.
  - *Fokus Code Review:* Bezpieczeństwo `Dockerfile` (non-root, brak sekretów w warstwach), izolacja sieci w Compose, poprawna obsługa nagłówków proxy i powtarzalny pipeline CI/CD.

---

## Moduł 11: Zaawansowana Infrastruktura — RabbitMQ, Azure, Terraform i Kubernetes

> [!IMPORTANT]
> Zgodnie z założeniami kursu moduł ten realizujemy **dopiero po pełnym opanowaniu Dockera, Linuxa, Nginx i podstawowych wdrożeń CI/CD w Module 10**.

- **Wymagania wstępne:** Moduł 10.
- **Budżet czasu:** **22h** (6h teoria architektury rozproszonej i chmury, 10h laboratorium praktyczne, 4h projekt cząstkowy, 2h egzamin i Code Review).
- **Technologie:** **RabbitMQ**, **MassTransit** (v8 OSS + analiza licencji v9 Commercial), **Microsoft Azure** (Azure Container Apps / App Service, Azure SQL, Azure Key Vault, Managed Identity, Application Insights), **Terraform**, **Kubernetes** (`kubectl`, Deployment, Service, Ingress, ConfigMap, Secret, Probes).
- **Cele kształcenia:**
  - Rozprzęganie usług (*decoupling*) za pomocą brokera wiadomości **RabbitMQ** z gwarancją dostarczenia (*At-Least-Once*, idempotentni konsumenci, *Transactional Outbox*, *Dead Letter Queue*).
  - Wdrażanie aplikacji .NET w chmurze **Microsoft Azure** z wykorzystaniem *Managed Identity* (zero haseł do bazy i Key Vaulta w plikach konfiguracyjnych!).
  - Deklaratywne zarządzanie infrastrukturą za pomocą **Terraform (IaC)** oraz rozumienie podstawowych obiektów **Kubernetes** i granic jego opłacalności.

### Zakres poszczególnych lekcji (Moduł 11)

1. **Lekcja 11.1: RabbitMQ od podstaw — Exchanges, Queues, Dead Letter Queues (DLQ) i wzorzec Transactional Outbox**
   - Komunikacja synchroniczna (HTTP) vs asynchroniczna (zdarzenia i kolejki): *Direct*, *Topic* i *Fanout Exchanges*, potwierdzenia `ack`/`nack`, kolejki zatrutych wiadomości (DLQ).
   - Problem podwójnego zapisu (*Dual Write* — zapis do SQL Server udał się, a publikacja do RabbitMQ padła) i jego rozwiązanie wzorcem **Transactional Outbox**.
2. **Lekcja 11.2: Abstrakcja z MassTransit — konsumenci, retry policies, Sagi oraz analiza licencji v8 vs v9**
   - Budowa konsumentów, polityk ponowień i wbudowanego Outboxa EF Core w **MassTransit** (na stabilnej wersji v8 Apache 2.0) wraz z omówieniem przejścia MassTransit v9 na licencję komercyjną i porównaniem z bezpośrednim użyciem `RabbitMQ.Client` przy komunikacji z serwisem w Pythonie.
3. **Lekcja 11.3: Chmura Microsoft Azure dla .NET — Container Apps, Azure SQL, Key Vault, Managed Identity i App Insights**
   - Mapowanie lokalnego stosu na usługi zarządzane w Azure: **Azure App Service** vs **Azure Container Apps**, **Azure SQL Database**, przechowywanie sekretów w **Azure Key Vault**, bezhasłowa autoryzacja przez **Managed Identity** (`DefaultAzureCredential`) i telemetria w **Application Insights**.
4. **Lekcja 11.4: Infrastructure as Code z Terraform — deklarowanie infrastruktury Azure w HCL, zmienne i zarządzanie stanem**
   - Dlaczego „wyklikiwanie” zasobów w portalu chmurowym nie skaluje się i utrudnia odtworzenie środowiska; składnia HCL (`provider "azurerm"`, `resource`, `variable`, `output`), komendy `terraform init / plan / apply` i bezpieczne przechowywanie pliku stanu (`tfstate`).
5. **Lekcja 11.5: Wprowadzenie do Kubernetes — Pody, Deploymenty, Services, Probes, Secrets i kryteria kiedy warto stosować K8s**
   - Architektura klastra Kubernetes w pigułce: pisanie manifestów YAML (`Deployment`, `Service`, `ConfigMap`, `Secret`, `Ingress`), podpinanie endpointów `/health/live` i `/health/ready` pod sondy K8s (`livenessProbe`, `readinessProbe`), skalowanie replik oraz trzeźwa ocena architektoniczna: kiedy wybrać Kubernetes (AKS), a kiedy prostszy Docker Compose lub Azure Container Apps.

- **Projekt cząstkowy (CampaignForge — Etap 11):** Asynchroniczne zlecanie ciężkich zadań przeliczania dużych segmentów z `.NET` do serwisu analitycznego przez **RabbitMQ** (z obsługą błędów i idempotentnością), przygotowanie modułu **Terraform** definiującego infrastrukturę Azure dla `CampaignForge` oraz zestawu referencyjnych manifestów **Kubernetes (`infra/k8s/`)**.
- **Egzamin Modułu 11:**
  - *Test:* 15 pytań (gwarancje dostarczania wiadomości, Outbox, idempotentność, Managed Identity w Azure, stan Terraforma, obiekty i sondy Kubernetes).
  - *Zadanie bez gotowca:* Zaprojektowanie idempotentnego konsumenta kolejki odpornego na zduplikowane komunikaty i awarie bazy oraz napisanie konfiguracji Terraform + manifestu K8s dla dwuusługowej aplikacji.
  - *Fokus Code Review:* Odporność na duplikaty wiadomości, brak sekretów w kodzie HCL/YAML, prawidłowo skonfigurowane limity zasobów i sondy zdrowia w K8s.

---

## Moduł 12: Projekt Końcowy „CampaignForge” — Finalizacja, Dokumentacja i Obrona

- **Wymagania wstępne:** Ukończone i zaliczone Moduły 1–11.
- **Budżet czasu:** **18h** (4h integracja końcowa i demo seed, 6h dokumentacja techniczna i diagramy, 4h audyt bezpieczeństwa i jakości, 4h końcowe Code Review i obrona projektu).
- **Technologie:** Cały stack wypracowany w Modułach 1–11.
- **Cele kształcenia:**
  - Doprowadzenie rozwijanego przez cały kurs systemu **CampaignForge** do standardu wyróżniającego repozytorium portfolio na GitHubie (uruchamialnego jedną komendą przez rekruterów lub tech leadów).
  - Stworzenie kompletnej dokumentacji inżynierskiej, diagramów architektury i bazy danych oraz przejście pełnej checklisty bezpieczeństwa.
  - Umiejętność obrony własnych decyzji architektonicznych podczas symulowanej rozmowy technicznej na stanowisko **Junior .NET Developer**.

### Zakres poszczególnych etapów (Moduł 12)

1. **Lekcja 12.1: Finalizacja integracji end-to-end i przygotowanie generatora danych demonstracyjnych (100% syntetycznych)**
   - Spięcie pełnego scenariusza biznesowego (import syntetycznych klientów -> scoring RFM w Pythonie -> dynamiczna segmentacja -> harmonogramowanie i symulacja kampanii w Hangfire -> podgląd na żywo w Razor Pages przez SignalR -> pełny Audit Log) oraz tryb demonstracyjny zasilający bazę realistycznymi danymi syntetycznych przy pierwszym starcie.
2. **Lekcja 12.2: Profesjonalna dokumentacja techniczna (`README.md`, instrukcja 1-komendowa, diagramy architektury i ERD, ADR)**
   - Przygotowanie wzorowego `README.md` projektu, instrukcji uruchomienia (`docker compose up --build`), pełnych diagramów architektury (C4 / Mermaid) i bazy danych (ERD), dokumentacji endpointów OpenAPI/Scalar oraz krótkich rejestrów decyzji architektonicznych (*Architecture Decision Records — ADR*, np. dlaczego EF Core + Dapper, dlaczego HybridCache, dlaczego wybrane podejście do mapowania).
3. **Lekcja 12.3: Audyt jakości, wydajności i bezpieczeństwa (checklista OWASP, skan podatności, walidacja logów i pokrycia testami)**
   - Samodzielne przejście pełnej checklisty bezpieczeństwa i jakości: weryfikacja uprawnień na wszystkich endpointach, testów jednostkowych i integracyjnych w pipeline CI, skanu podatności pakietów NuGet/Python, planów zapytań SQL dla głównych widoków i czystości logów (zero wycieków PII i sekretów).
4. **Lekcja 12.4: Egzamin końcowy i symulacja technicznej obrony projektu (Code Review + pytania architektoniczne)**
   - Kompleksowe Code Review całego repozytorium przeprowadzone przez instruktora według 7 kryteriów produkcyjnych oraz sesja pytań „dlaczego tak to zaprojektowałeś i jak zachowa się system, gdy padnie baza / Redis / mikroserwis Pythona?”.
