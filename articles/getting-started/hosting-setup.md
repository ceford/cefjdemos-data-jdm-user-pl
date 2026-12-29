<!--
{
    "source": "https://docs.joomla.org/J4.x:Hosting_Setup",
    "title": "Konfiguracja hostingu",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Ta strona zawiera wskazówki dla osób, które dopiero zaczynają korzystać
z technologii hostingu. Możesz skonfigurować witrynę na własnym laptopie
lub komputerze stacjonarnym. Nazywa się to hostingiem lokalnym i jest to
dobry sposób na eksperymentowanie z nowymi funkcjami, a przy tym jest
całkowicie bezpłatny. Aby udostępnić zawartość witryny reszcie świata,
potrzebujesz konta w usłudze hostingowej, za którą trzeba będzie zapłacić.

## Oprogramowanie pomocnicze

Joomla! jest aplikacją zależną od trzech elementów oprogramowania
pomocniczego: języka skryptowego PHP, bazy danych (MySQL, MariaDB lub
PostgreSQL) oraz serwera WWW (Apache, Nginx, Microsoft IIS lub ...). Poniższe
tabele przedstawiają numery wersji:

- **Zalecane**: wersja do użycia lub nowsza.
- **Wspierane**: najniższa wersja, dla której Joomla! naprawia błędy.
- **Minimalne**: najniższa wersja, która działa. Jeśli używasz wersji niższej
  niż **Wspierane**, musisz samodzielnie rozwiązywać wszelkie problemy.

### Wymagania dla Joomla! 6.x

| Oprogramowanie  | Zalecane | Wspierane | Minimalne     |
|-----------------|----------|-----------|---------------|
| PHP             | 8.4      | 8.3.0     | 8.3.0         |
| **Bazy danych** |          |           |               |
| MySQL           | 8.4      | 8.0.13    | 8.0.13        |
| MariaDB         | 12.0     | 10.6      | 10.4          |
| PostgreSQL      | 17.6     | 14.0      | 12.0          |
| **Serwery WWW** |          |           |               |
| Apache          | 2.4      | 2.4       | Nie określono |
| Nginx           | 1.29     | 1.26      | Nie określono |
| Microsoft IIS   | 10       | 10        | Nie określono |

### Wymagania dla Joomla! 5.x

| Oprogramowanie  | Zalecane | Wspierane | Minimalne |
|-----------------|----------|-----------|-----------|
| PHP             | 8.3      | 8.1.0     | 8.1.0     |
| **Bazy danych** |          |           |           |
| MySQL           | 8.1      | 8.0.13    | 8.0.13    |
| MariaDB         | 11.1.0   | 10.4.0    | 10.4.0    |
| PostgreSQL      | 16.0     | 12.0      | 12.0      |
| **Serwery WWW** |          |           |           |
| Apache          | 2.4      | 2.4       | 2.4       |
| Nginx           | 1.25     | 1.21      | 1.21      |
| Microsoft IIS   | 10       | 10        | 10        |

## Usługi hostingowe

Komercyjne usługi hostingowe zapewniają wszystko, czego potrzebujesz do
obsługi witryny. Niektóre oferują również instalację jednym kliknięciem
popularnych aplikacji, takich jak systemy zarządzania treścią, fora
dyskusyjne, wiki i inne. Pamiętaj jednak: eksperci z forum Joomla nie
zalecają korzystania z instalacji Joomla jednym kliknięciem.

Każda usługa hostingowa oferuje różne plany w różnych przedziałach cenowych.
Im więcej płacisz, tym więcej otrzymujesz miejsca na dysku i przepustowości,
a także więcej adresów e-mail, baz danych itd. Niektóre oferują również
bezpłatną nazwę domeny. Zazwyczaj za nazwę domeny trzeba zapłacić oraz uiścić
niewielką roczną opłatę rejestracyjną.

## Bezpłatny hosting

Nie istnieje coś takiego jak bezpłatny hosting! Jednak usługa hostingowa
będąca partnerem Joomla oferuje bezpłatną witrynę Joomla w domenie joomla.com.
Daje to możliwość wypróbowania w pełni funkcjonalnej witryny Joomla całkowicie
bezpłatnie. Przypomina to plan hostingu współdzielonego, ale z ograniczeniami
i częstymi zachętami do przejścia na płatny plan. Ponadto bezpłatny plan trzeba
odnawiać co 30 dni, w przeciwnym razie zostanie zakończony. Poniższy artykuł
przedstawia kroki wymagane do skonfigurowania bezpłatnej witryny Joomla.

* [Bezpłatny hosting Joomla](jdocmanual?article=user/hosting/free-hosting)

Jeśli okaże się, że Joomla Ci odpowiada, możesz przejść na płatny plan lub
poszukać innej usługi hostingowej dostosowanej do swoich potrzeb i budżetu.

## Hosting współdzielony

Możesz uzyskać minimalny plan hostingowy za około £/$/e50 rocznie. Ten poziom
planu jest często określany jako hosting współdzielony i nadaje się do
wszystkiego, co nie obejmuje poufnych danych. Firmy powinny zasięgnąć
specjalistycznej porady dotyczącej odpowiednich planów hostingowych. Wybór
usługi hostingowej nie jest pozbawiony problemów. Najtańsza opcja może mieć
nadmiernie restrykcyjne ustawienia *php.ini*, które nie są widoczne w jej
reklamach. Niektóre usługi mogą mieć złą reputację pod względem obsługi.

Jeśli zdecydujesz się na plan hostingu współdzielonego, sprawdź następujące kwestie:

- Obsługa aplikacji PHP, takich jak Joomla, WordPress i Mediawiki.
- Przestrzeń dyskowa: 500 MB to absolutne minimum. 1 GB lub więcej będzie lepszym rozwiązaniem,
  jeśli planujesz używać wielu obrazów.
- Liczba baz danych: Joomla korzysta z jednej, ale wkrótce może się okazać, że potrzebujesz 5
  lub 10 albo więcej. Niektóre plany oferują nieograniczoną liczbę baz w ramach całkowitego
  przydziału przestrzeni dyskowej.
- Rozmiar bazy danych: przy włączonym inteligentnym wyszukiwaniu baza danych może bardzo szybko rosnąć.
  Jeśli hosting współdzielony ogranicza rozmiar bazy danych, ważne będzie ustalenie, jaki jest ten limit.
  Może to spowodować, że witryna przestanie działać.
- Liczba adresów e-mail: jak najwięcej!
- Liczba połączeń HTTP i DB z serwerem, którą niektórzy dostawcy hostingu
  współdzielonego ograniczają
- Kopie zapasowe: jak są wykonywane i czy istnieje dokument Warunków świadczenia usług (TOS),
  określający, kto odpowiada za kopie zapasowe.

Sprawdź również oferowany panel sterowania i platformę. Sądząc po wpisach na forum,
większość dostawców korzysta z cPanel w systemie Linux. Usługa hostingowa powinna zapewniać całe
podstawowe oprogramowanie do obsługi witryn internetowych:

- Serwer WWW Apache 2.4+ — *indeksowanie katalogów* powinno być wyłączone. Obsługiwane są również:
  - Nginx 1.18+ (mniej użytkowników, a więc mniejsza pomoc na forum)
  - Microsoft IIS\[6\] (mniej użytkowników, a więc mniejsza pomoc na forum)
- Baza danych MySQLi 8.1+ lub klon MariaDB z obsługą InnoDB. Obsługiwane są również:
  - PostgreSQL 11.0+ (mniej użytkowników, a więc mniejsza pomoc na forum).
- Zalecany jest PHP 8+.
- Narzędzie do zarządzania bazami danych phpMyAdmin.

Przed zakupem sprawdź następujące minimalne wymagania PHP dla Joomla:

- *memory_limit* — minimum: 256M
- *upload_max_filesize* — minimum: 64M
- *post_max_size* — minimum: 64M
- *max_execution_time* — zalecane: 30
- *allow_url_fopen* — true

Wiele z tych parametrów może być ustawianych przez użytkownika w cPanel. Zapytaj,
czy jest to możliwe.

Jeśli kupiłeś nazwę domeny, usługa hostingowa skonfiguruje ją za Ciebie. Powinna również
udostępnić adres IP do użycia do czasu, aż rejestracja domeny zostanie rozpropagowana do
serwerów nazw domen (DNS), co zwykle zajmuje kilka godzin.

Poniższy artykuł pokazuje, czego można oczekiwać po zakupie planu hostingowego, który
obejmuje interfejs użytkownika cPanel.

* [Hosting cPanel](jdocmanual?article=user/hosting/cpanel-hosting)

## Hosting VPS

Plan hostingu na wirtualnym serwerze prywatnym (VPS) zapewnia pełny dostęp do serwera,
który współdzieli sprzęt. Zachowuje się on jak dedykowany komputer. Możesz zatrzymywać
i uruchamiać serwer, ponownie go uruchamiać oraz instalować własne oprogramowanie dokładnie tak,
jak na komputerze stacjonarnym. Możesz tworzyć konta dla poszczególnych użytkowników,
tak jak w przypadku hostingu współdzielonego. Zazwyczaj możesz włączyć niektóre funkcje,
które zwykle nie są dozwolone na kontach hostingu współdzielonego.

Plany hostingu dedykowanego i chmurowego są podobne w założeniu, ale oferują albo
dedykowane zasoby, albo zasoby dostosowane do Twoich potrzeb.

Te zaawansowane plany nie są tutaj omawiane.

## Hosting lokalny

Większość osób tworzących witryny internetowe przechowuje lokalne kopie na laptopie lub
komputerze stacjonarnym, aby testować aktualizacje lub nowe rozszerzenia albo wypróbowywać
nowe projekty. Skonfigurowanie lokalnej witryny deweloperskiej wymaga pewnej wiedzy technicznej,
ale dość łatwo jest postępować zgodnie z prostymi instrukcjami.

Poniższe artykuły opisują sposób konfigurowania hostingu lokalnego na różnych typach
komputerów stacjonarnych lub laptopów:

* [Hosting lokalny w systemie Windows](jdocmanual?article=user/hosting/local-hosting-on-windows) tylko dla systemu Windows
* [Hosting lokalny z XAMPP](jdocmanual?article=user/hosting/local-hosting-with-xampp) dla systemów Linux, Mac i Windows.
* [Hosting lokalny w systemie Linux](jdocmanual?article=user/hosting/local-hosting-on-linux)

*Przetłumaczone przez openai.com*