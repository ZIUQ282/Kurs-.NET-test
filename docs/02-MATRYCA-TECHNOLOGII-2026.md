# Matryca Technologii 2026 — Klasyfikacja, Ocena Architektoniczna i Status Licencyjny

Dokument stanowi przewodnik technologiczny kursu według stanu ekosystemu .NET na **grudzień 2026 roku**. Wyjaśnia wybór wersji bazowej, dzieli cały stack na technologie **Obowiązkowe**, **Zalecane** oraz **Opcjonalne / Zaawansowane**, szczegółowo ocenia wszystkie **14 technologii dodatkowych** z wymagań kursu oraz zestawia style budowania aplikacji webowych w ASP.NET Core.

---

## 1. Wybór Wersji Platformy: Dlaczego .NET 10 LTS?

| Wersja .NET | Język C# | Typ wsparcia | Data premiery | Koniec wsparcia Microsoft | Decyzja w kursie |
|:---|:---|:---|:---|:---|:---|
| **.NET 8** | C# 12 | LTS | Listopad 2023 | **10 listopada 2026 (EOL!)** | **Nie używamy do nowych projektów** — zakończone wsparcie bezpieczeństwa. |
| **.NET 9** | C# 13 | STS | Listopad 2024 | **10 listopada 2026 (EOL!)** | **Nie używamy** — wersja STS po zakończeniu cyklu życia. |
| **.NET 10** | **C# 14** | **LTS (3 lata)** | Listopad 2025 | **14 listopada 2028** | **GŁÓWNA PLATFORMA KURSU** — aktualny, stabilny standard produkcyjny w firmach. |
| **.NET 11** | C# 15 | STS (2 lata) | Listopad 2026 | 14 listopada 2028 | Omawiamy najważniejsze nowości jako kontekst rozwojowy, ale kod produkcyjny opieramy na stabilnym **.NET 10 LTS**. |

> [!WARNING]
> Bardzo wiele materiałów w internecie z lat 2023–2024 wciąż pokazuje konfiguracje z **.NET 8** (np. domyślny `Swashbuckle.AspNetCore`, stare pakiety `Microsoft.Extensions.Http.Polly` v7 czy płatne dziś w nowych wersjach biblioteki bez wzmianki o zmianie licencji). W trakcie kursu każdorazowo zaznaczamy, co jest aktualnym standardem .NET 10, a co spotkasz wyłącznie podczas utrzymywania starszego kodu (*legacy*).

---

## 2. Pełna Tabela Klasyfikacji Technologii

| Obszar | Technologia / Zagadnienie | Kategoria dla Juniora | Moduł | Uzasadnienie praktyczne |
|:---|:---|:---:|:---:|:---|
| **Fundamenty .NET** | C# 14, .NET 10 SDK & CLI, NuGet | **Obowiązkowe** | M01 | Codzienne narzędzia pracy każdego programisty .NET. |
| **Fundamenty .NET** | OOP, Interfaces vs Abstract Classes, SOLID | **Obowiązkowe** | M02 | Podstawa projektowania testowalnego kodu i rozmów rekrutacyjnych. |
| **Fundamenty .NET** | Generics, LINQ, Exception Handling | **Obowiązkowe** | M01, M02 | Używane w niemal każdym pliku produkcyjnego kodu C#. |
| **Fundamenty .NET** | `async`/`await`, `Task`, `CancellationToken` | **Obowiązkowe** | M03 | Cały nowoczesny I/O w ASP.NET Core i EF Core jest asynchroniczny. |
| **Fundamenty .NET** | Dependency Injection, Configuration, Logging | **Obowiązkowe** | M03 | Rdzeń architektury hosta .NET (`WebApplicationBuilder` / `Host`). |
| **Fundamenty .NET** | Delegates & Events, `Channel<T>` | **Zalecane** | M02, M03 | Kluczowe do zrozumienia LINQ, architektury zdarzeniowej i kolejek w pamięci. |
| **ASP.NET Core** | Web API, REST, HTTP/HTTPS, Routing, Controllers | **Obowiązkowe** | M04 | Najczęstsze zadanie Junior .NET Developera — budowa i rozwój backendowego API. |
| **ASP.NET Core** | Minimal APIs, Middleware, Model Binding, DTO | **Obowiązkowe** | M04 | Standard w .NET 10; musisz rozumieć potok HTTP i separację modeli API od bazy. |
| **ASP.NET Core** | OpenAPI 3.1 (`Microsoft.AspNetCore.OpenApi` + `Scalar` / Swagger) | **Obowiązkowe** | M04 | Dokumentacja i testowanie kontraktu API (nowy standard .NET 9/10 + znajomość Swaggera). |
| **ASP.NET Core** | Data Validation (**FluentValidation** + Data Annotations), Filters | **Zalecane** *(blisko obowiązkowego)* | M04 | W projektach komercyjnych FluentValidation jest de facto standardem czystej walidacji. |
| **ASP.NET Core** | **Razor Pages** oraz **ASP.NET Core MVC** | **Zalecane** | M04 | Idealne do budowy paneli i aplikacji webowych SSR bez ciężkich frameworków JS. |
| **Bazy danych** | Microsoft SQL Server, SSMS, T-SQL | **Obowiązkowe** | M05 | Dominujący silnik relacyjny w korporacyjnych projektach .NET (+ Twój kontekst zawodowy). |
| **Bazy danych** | Entity Framework Core 10, LINQ to Entities, Migrations | **Obowiązkowe** | M05 | Podstawowy ORM w ekosystemie .NET — wymagany w ~90% ofert pracy. |
| **Bazy danych** | Relationships, Transactions, Indexes, Execution Plans | **Obowiązkowe** | M05 | Chronią przed awariami spójności danych i „zabiciem” bazy wolnymi zapytaniami. |
| **Bazy danych** | **Dapper** | **Zalecane** | M05 | Najpopularniejszy micro-ORM używany obok EF Core do szybkich zapytań raportowych. |
| **Bazy danych** | **PostgreSQL** (`Npgsql`) | **Zalecane** | M05 | Drugi najważniejszy silnik bazodanowy dla nowoczesnych wdrożeń .NET na Linuxie/w chmurze. |
| **Testowanie i jakość** | **xUnit**, Unit Testing, Mocking (**NSubstitute** / Moq) | **Obowiązkowe** | M06 | Kod bez testów jednostkowych nie przechodzi dziś profesjonalnego Code Review. |
| **Testowanie i jakość** | Integration & API Testing (`WebApplicationFactory` + **Testcontainers**) | **Obowiązkowe** | M06 | Prawdziwa weryfikacja działania endpointów, routingu, autoryzacji i zapytań SQL. |
| **Testowanie i jakość** | Refactoring, Code Review, Debugging | **Obowiązkowe** | M06 | Niezbędne do samodzielnego utrzymywania i rozwijania istniejących systemów. |
| **Testowanie i jakość** | Profiling (`dotnet-counters`, `dotnet-trace`, `BenchmarkDotNet`) | **Opcjonalne / Zaawansowane** *(podstawy zalecane)* | M06 | Pozwala mierzyć zamiast zgadywać przy problemach z CPU i pamięcią. |
| **Bezpieczeństwo** | ASP.NET Core Identity, AuthN & AuthZ, **JWT**, Role & Claims | **Obowiązkowe** | M07 | Fundament kontroli dostępu w niemal każdej aplikacji biznesowej. |
| **Bezpieczeństwo** | Password Hashing, Secrets Management, bezpieczna obsługa PII | **Obowiązkowe** | M07 | Krytyczne minimum odpowiedzialności inżynierskiej i zgodności z RODO. |
| **Bezpieczeństwo** | **OWASP Top 10** (SQLi, XSS, CSRF, SSRF), CORS | **Obowiązkowe** | M07 | Świadomość najczęstszych ataków i wbudowanych w .NET mechanizmów obronnych. |
| **Bezpieczeństwo** | **OAuth 2.0**, **OpenID Connect (OIDC)**, **Rate Limiting** | **Zalecane** | M07 | Standard logowania korporacyjnego (SSO / Entra ID) i ochrony publicznych API. |
| **DevOps** | Git & GitHub, **Docker**, **Docker Compose** | **Obowiązkowe** | M01, M10 | Standard lokalnego środowiska deweloperskiego i dostarczania aplikacji. |
| **DevOps** | Podstawy **Linux**, **SSH**, **GitHub Actions (CI/CD)**, App Logging | **Obowiązkowe** | M03, M10 | Większość kontenerów .NET 10 działa na Linuxie i buduje się w automatycznych pipeline'ach. |
| **DevOps** | **Nginx** (Reverse Proxy), Monitoring, **Azure** (podstawy PaaS) | **Zalecane** | M10, M11 | Pozwala samodzielnie wystawić bezpieczną aplikację z HTTPS na własnym VPS lub w Azure. |
| **DevOps** | **Kubernetes**, **Terraform** | **Opcjonalne / Zaawansowane** | M11 | Na poziomie Juniora wystarczy rozumieć koncepcje i czytać manifesty — nie musisz być administratorem klastra. |
| **Python + .NET** | Python 3.12+, `venv`, `typing`, OOP, `HTTPX`/`Requests`, **FastAPI**, **Pydantic**, **Pytest** | **Obowiązkowe** *(w ramach ścieżki hybrydowej kursu)* | M09 | Pozwala budować czyste usługi pomocnicze i automatyzację integrowaną z .NET przez REST. |
| **Python + .NET** | **Pandas**, **SQLAlchemy 2.0** | **Zalecane** | M09 | Świetne uzupełnienie .NET w zadaniach ETL, czyszczenia danych i analityki. |

---

## 3. Ocena Architektoniczna 14 Dodatkowych Technologii (Sekcja 4 Wymagań)

Zgodnie z zasadą inżynierskiego pragmatyzmu nie wrzucamy bibliotek tylko po to, aby wydłużyć CV. Poniżej znajduje się ocena każdego z 14 narzędzi: jaki problem rozwiązuje, kiedy go **nie** używać, status w 2026 roku i miejsce w naszym projekcie **CampaignForge**.

### 1. Serilog — *Kategoria: Zalecane (praktyczny standard rynkowy)*
- **Jaki problem rozwiązuje:** Rozszerza wbudowany `ILogger<T>` o bogate logowanie strukturalne (zapis zdarzeń jako obiekty JSON z właściwościami, a nie płaski tekst), łatwe dopinanie kontekstu (`CorrelationId`, `UserId`) i wysyłkę logów do plików, konsoli lub systemów centralnych.
- **Kiedy NIE jest potrzebny:** W malutkich narzędziach CLI jednorazowego użytku.
- **Czy warto znać jako Junior:** **Zdecydowanie tak** — spotkasz go w większości komercyjnych projektów .NET.
- **W kursie:** Moduł 3 (od Etapu 3 w `CampaignForge`, z maskowaniem danych PII).

### 2. FluentValidation — *Kategoria: Zalecane / Obowiązkowe w praktyce komercyjnej*
- **Jaki problem rozwiązuje:** Oddziela złożone reguły walidacji danych wejściowych od klas DTO (zamiast oblepiania właściwości dziesiątkami ograniczonych atrybutów `[Required]`, `[RegularExpression]`), umożliwia warunkową walidację między polami i bardzo łatwe testowanie jednostkowe.
- **Kiedy NIE jest potrzebny:** Przy trywialnych endpointach z 1–2 prostymi polami, gdzie wystarczą standardowe Data Annotations.
- **Czy warto znać jako Junior:** **Tak**, to najpopularniejsza biblioteka walidacyjna w .NET.
- **W kursie:** Moduł 4 i Moduł 6 (walidacja DTO kampanii i reguł segmentów + testy `TestValidate`).

### 3. Polly (v8 + `Microsoft.Extensions.Http.Resilience`) — *Kategoria: Zalecane*
- **Jaki problem rozwiązuje:** Uodparnia komunikację sieciową (wywołania zewnętrznych REST API, mikroserwisu Pythonowego) na chwilowe błędy sieci: realizuje *Retry with Exponential Backoff & Jitter*, *Circuit Breaker* (odcięcie przeciążonej usługi) oraz *Timeout*.
- **Uwaga na przestarzałe przykłady:** Używamy wyłącznie **Polly v8** przez oficjalny pakiet Microsoftu `Microsoft.Extensions.Http.Resilience` (stary pakiet `Microsoft.Extensions.Http.Polly` jest przestarzały).
- **Czy warto znać jako Junior:** **Tak** — uczy myślenia o tym, że sieć zawsze bywa zawodna.
- **W kursie:** Moduł 8 i Moduł 9 (komunikacja `.NET <-> Python FastAPI`).

### 4. Redis (wraz z `HybridCache` w .NET 10) — *Kategoria: Zalecane*
- **Jaki problem rozwiązuje:** Przechowuje w pamięci RAM dane tymczasowe i często odczytywane wyniki kosztownych zapytań SQL współdzielone między wieloma instancjami aplikacji, chroniąc bazę relacyjną przed przeciążeniem.
- **Kiedy NIE jest potrzebny:** Gdy aplikacja działa na jednej instancji i ma niewielki ruch — wtedy na start wystarcza lokalny `IMemoryCache`.
- **Czy warto znać jako Junior:** **Tak**, podstawy strategii *Cache-Aside*, TTL i inwalidacji w połączeniu z nowym `HybridCache` w .NET 10 dają ogromny plus na rozmowie technicznej.
- **W kursie:** Moduł 8 i Moduł 10 (cache statystyk segmentów w `CampaignForge` uruchamiany w Docker Compose).

### 5. Hangfire — *Kategoria: Zalecane*
- **Jaki problem rozwiązuje:** Zapewnia trwałe wykonywanie zadań w tle i zadań cyklicznych (*cron*) zapisanych w bazie danych (SQL Server / Redis) — jeśli serwer zrestartuje się w połowie zadania, Hangfire bezpiecznie je ponowi, oferując przy tym gotowy panel monitoringu.
- **Kiedy NIE jest potrzebny:** Dla bardzo prostych, nietrwałych pętli pomocniczych w pamięci (wystarczy wbudowany `BackgroundService` + `PeriodicTimer`) lub w ogromnych architekturach opartych w całości na brokerach zdarzeń.
- **Czy warto znać jako Junior:** **Tak** — bardzo często stosowany w systemach biznesowych .NET do raportów, e-maili i synchronizacji danych.
- **W kursie:** Moduł 8 (harmonogramowanie wysyłki kampanii i nocne przeliczanie segmentów).

### 6. AutoMapper — *Kategoria: Opcjonalne (WAŻNA ZMIANA LICENCYJNA 2025/2026!)*
- **Jaki problem miał rozwiązywać:** Automatyczne przepisywanie właściwości między klasami (np. Encja -> DTO) na podstawie konwencji nazw.
- **Dlaczego w 2026 roku NIE rekomendujemy go do nowych projektów:**
  1. **Zmiana licencji:** Od wersji **v15+ (2025/2026)** AutoMapper przeszedł na **płatną licencję komercyjną** (Lucky Penny Software).
  2. **Wady techniczne:** Ukrywa błędy mapowania aż do uruchomienia (runtime reflection), utrudnia nawigację *Find All References* w IDE i spowalnia działanie.
- **Nasze podejście w kursie (Moduł 3):** Uczymy nowoczesnego, darmowego generatora kodu **Mapperly** (MIT, generuje czysty kod C# podczas kompilacji, zero refleksji!) oraz jawnych metod rozszerzających `.ToDto()`, a składnię `Profile` / `CreateMap` z **AutoMappera** pokazujemy porównawczo, abyś bez problemu odnalazł się w starszych projektach w pracy.

### 7. MediatR — *Kategoria: Opcjonalne (WAŻNA ZMIANA LICENCYJNA 2025/2026!)*
- **Jaki problem rozwiązuje:** Implementuje wzorzec *Mediator* wewnątrz procesu — oddziela nadawcę żądania (np. kontroler API) od klasy wykonującej logikę (`CommandHandler` / `QueryHandler`) i pozwala wpinać wspólne zachowania przekrojowe (*Pipeline Behaviors*, np. logowanie, walidację).
- **Dlaczego wymagana jest ostrożność w 2026 roku:** Od wersji **v13+** MediatR również przeszedł na **płatną licencję komercyjną**. Ponadto w małych projektach CRUD bywa nadużywany jako zbędna warstwa pośrednia.
- **Nasze podejście w kursie (Moduł 3):** Zamiast ślepo instalować płatną paczkę, napiszemy własny, przejrzysty interfejs `ICommandHandler<TCommand, TResult>` rejestrowany w DI (ok. 40–50 linii czystego C#, dzięki czemu zrozumiesz wzorzec w 100% od środka!), omówimy otwartoźródłowy zamiennik `Mediator` (source-generated) oraz pokażemy jak czytać kod korzystający z klasycznego `MediatR` w starszych systemach.

### 8. Azure — *Kategoria: Zalecane (podstawy PaaS obowiązkowe na rynku polskim)*
- **Jaki problem rozwiązuje:** Zdejmuje z zespołu konieczność fizycznego utrzymywania serwerów, kopii zapasowych bazy SQL i rotacji sekretów kryptograficznych; naturalna chmura pierwszego wyboru dla firm piszących w .NET.
- **Czy warto znać jako Junior:** **Tak**, na poziomie rozumienia podstawowych usług (**Azure Container Apps / App Service**, **Azure SQL**, **Azure Key Vault**, **Managed Identity**), wprowadzanych po zrozumieniu jak aplikacja działa na zwykłym Linuxie i w Dockerze.
- **W kursie:** Moduł 11.

### 9. OpenTelemetry — *Kategoria: Zalecane*
- **Jaki problem rozwiązuje:** Otwarty, niezależny od dostawcy chmury standard zbierania śladów rozproszonych (*Traces*), metryk (*Metrics*) i logów — pozwala prześledzić jedno kliknięcie użytkownika od ASP.NET Core, przez zapytanie SQL Server, aż po funkcję w mikroserwisie Python FastAPI.
- **Czy warto znać jako Junior:** **Tak** — w .NET 9/10 OpenTelemetry jest natywnie wspierane przez Microsoft i zastępuje starsze, zamknięte SDK telemetryczne.
- **W kursie:** Moduł 8 i Moduł 9.

### 10. SignalR — *Kategoria: Opcjonalne / Zaawansowane (świetny dodatek do naszego SSR)*
- **Jaki problem rozwiązuje:** Pozwala serwerowi ASP.NET Core aktywnie wypychać powiadomienia do przeglądarki w czasie rzeczywistym (WebSockets) bez konieczności budowania ciężkiego SPA w React/Angular.
- **Kiedy NIE jest potrzebny:** W klasycznych operacjach CRUD niewymagających natychmiastowej aktualizacji ekranu na żywo.
- **W kursie:** Moduł 8 (aktualizacja paska postępu masowego importu i wysyłki kampanii w panelu Razor Pages).

### 11. RabbitMQ — *Kategoria: Opcjonalne / Zaawansowane*
- **Jaki problem rozwiązuje:** Broker kolejek wiadomości umożliwiający niezawodną, asynchroniczną komunikację między usługami (gdy mikroserwis analityczny jest chwilowo wyłączony lub przeciążony, wiadomości czekają bezpiecznie w kolejce zamiast powodować błędy HTTP 503).
- **Kiedy NIE jest potrzebny:** W prostym monolicie bez integracji międzyusługowych i bez skokowych obciążeń wsadowych.
- **Czy warto znać jako Junior:** Podstawowa znajomość koncepcji kolejek, `ack/nack`, DLQ i idempotentności mocno wyróżnia kandydata na tle innych juniorów.
- **W kursie:** Moduł 11 (asynchroniczne zlecenia scoringu dużych segmentów `.NET -> RabbitMQ -> Konsument`).

### 12. MassTransit — *Kategoria: Opcjonalne / Zaawansowane (UWAGA LICENCYJNA v9!)*
- **Jaki problem rozwiązuje:** Nakłada wysokopoziomową abstrakcję w C# nad brokerami wiadomości (RabbitMQ, Azure Service Bus): automatyzuje serializację, topologię kolejek, polityki ponowień, wzorzec *Transactional Outbox* z EF Core oraz Sagi.
- **Status w 2026 roku:** Wersja **MassTransit v8** pozostaje na otwartej licencji **Apache 2.0**, natomiast wydana w 2026 r. wersja **v9** przeszła na model komercyjny. W Module 11 uczymy najpierw surowych fundamentów RabbitMQ, a następnie pokazujemy jak działa MassTransit v8 i jakie alternatywy rozważa się w nowych systemach.

### 13. Terraform — *Kategoria: Opcjonalne / Zaawansowane*
- **Jaki problem rozwiązuje:** Pozwala definiować infrastrukturę chmurową jako wersjonowany w Git kod (*Infrastructure as Code*), dzięki czemu środowiska testowe i produkcyjne są w 100% powtarzalne.
- **Czy warto znać jako Junior:** Od Junior .NET Developera nikt nie oczekuje pisania skomplikowanych modułów Terraform od zera, ale umiejętność przeczytania pliku `.tf` i zrozumienia skąd biorą się zasoby w Azure ogromnie ułatwia współpracę z zespołem DevOps.
- **W kursie:** Moduł 11 (po opanowaniu Dockera, Linuxa i podstaw Azure).

### 14. Elasticsearch / OpenSearch — *Kategoria: Opcjonalne / Zaawansowane*
- **Jaki problem rozwiązuje:** Silnik wyszukiwania pełnotekstowego (rozmyte wyszukiwanie z odmianą słów na milionach dokumentów) oraz analityki ogromnych wolumenów logów (stos ELK / OpenSearch Dashboards).
- **Kiedy NIE jest potrzebny:** Jako podstawowa baza danych aplikacji lub gdy wyszukiwanie po indeksach SQL Server / PostgreSQL (`GIN` / Full-Text Search) w zupełności wystarcza — dokładanie klastra OpenSearch na start projektu to klasyczny błąd przeinżynierowania.
- **W kursie:** Moduł 8 (Lekcja 8.5 — architektura centralnego zbierania logów z Serilog/OpenTelemetry i kryteria kiedy wprowadzić OpenSearch zamiast zapytań SQL).

---

## 4. Porównanie Sposobów Budowania Aplikacji w ASP.NET Core (Zapowiedź Modułu 4)

W Module 4 przećwiczymy w kodzie wszystkie cztery podejścia. Poniższa tabela stanowi punkt odniesienia przy podejmowaniu decyzji architektonicznych (szczególnie przy założeniu **braku rozbudowanych frameworków JS**):

| Podejście | Co zwraca serwer? | Główne zalety | Kiedy wybrać? | Kiedy unikać? |
|:---|:---|:---|:---|:---|
| **ASP.NET Core Web API (Controllers)** | Dane (`JSON` / `ProblemDetails`) | Wyraźna struktura klasowa, bogate wsparcie filtrów (`Action Filters`), czytelne grupowanie dużych obszarów biznesowych, pełna znajomość w każdym zespole .NET. | Rozbudowane systemy REST API z wieloma powiązanymi operacjami na zasobach, zespoły ceniące klasyczną konwencję klas kontrolerów. | Bardzo małe mikroserwisy z kilkoma prostymi endpointami, gdzie ceremonia kontrolerów jest zbędna. |
| **Minimal APIs (.NET 10)** | Dane (`JSON` / `TypedResults`) | Zwięzłość, nieco mniejszy narzut pamięci/CPU, kompatybilność z Native AOT, świetna integracja z *Vertical Slice Architecture* i `RouteGroupBuilder`. | Mikroserwisy, lekkie i nowoczesne REST API, wewnętrzne bramki integracyjne, szybkie endpointy z silnie typowanym `TypedResults`. | Gdy bez dyscypliny zespołu wszystkie endpointy lądują w jednym gigantycznym pliku `Program.cs` (pokażemy jak dzielić je czysto na moduły!). |
| **Razor Pages** | Gotowy **HTML** renderowany na serwerze (SSR) | Najprostszy i najbardziej spójny model dla UI opartego o strony (`Widok .cshtml` + `PageModel .cshtml.cs` obok siebie), wbudowana ochrona CSRF, Tag Helpers, **zero konieczności pisania w frameworkach JS**. | Panele administracyjne, dashboardy wewnętrzne, formularze biznesowe (jak nasz panel operacyjny w **CampaignForge**), aplikacje webowe budowane przez backendowca ze znajomością HTML/CSS. | Aplikacje typu bogaty edytor graficzny online / gra przeglądarkowa wymagająca ciężkiej logiki po stronie klienta. |
| **ASP.NET Core MVC** | Gotowy **HTML** (lub dane) przez `Controller` + `View` | Pełne rozdzielenie routingu/kontrolera od widoków, sprawdzone w bardzo dużych, wieloletnich portalach serwerowych ze złożonym współdzieleniem widoków. | Utrzymanie i rozwój istniejących dużych systemów korporacyjnych .NET oraz złożone portale SSR o niestandardowym routingu. | Nowe, prostsze interfejsy formularzowo-stronicowe — Microsoft oficjalnie rekomenduje dziś **Razor Pages** jako domyślny, czystszy wybór dla nowych stron SSR. |
