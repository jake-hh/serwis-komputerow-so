# Temat 6 – Serwis komputerów

## Opis zadania

Serwis komputerów czynny w godzinach od T<sub>p</sub> do T<sub>k</sub>. Obsługiwane marki: A, E, I, O, U, Y (Y tylko gdy w kolejce do naprawy nie ma marki U). Pozostałe marki (A–Z) są odrzucane.

Stanowiska naprawy (technicy IT):
- st. 1 – A, E
- st. 2 – I
- st. 3 – O
- st. 4 – U, Y

Zasady:
- dzienny limit roboczogodzin dla stanowisk 1–4; po jego wyczerpaniu komputery nie są przyjmowane,
- czas naprawy zależy od marki komputera i zakresu naprawy,
- klient przychodzący poza godzinami pracy czeka tylko przy usterce krytycznej lub gdy do otwarcia zostało mniej niż T1; usterki krytyczne:
  - komputer się nie uruchamia,
  - awaria dysku z ważnymi danymi,
  - zalanie komputera,
- pracownik serwisu ustala z klientem zakres, szacowany czas i koszt naprawy (cennik min. 20 usług); ok. 5% klientów odrzuca warunki,
- ok. 20% napraw ujawnia dodatkowe usterki; technik IT przekazuje informację pracownikowi serwisu, który pyta klienta; ok. 25% klientów odmawia rozszerzenia zakresu; rozszerzenie zakresu może (nie musi) wydłużyć czas naprawy,
- po naprawie technik przekazuje formularz pracownikowi serwisu, który ustala kwotę; klient płaci w kasie i odbiera komputer,
- 2 stanowiska obsługi klienta, min. 1 czynne; drugie otwiera się, gdy w kolejce jest więcej niż K1 klientów (K1 ≥ 4); gdy łączna liczba klientów we wszystkich kolejkach ≤ 4, zamyka się stanowisko z krótszą kolejką (wcześniej obsługuje ustawionych w niej klientów); klienci wybierają najkrótszą kolejkę.

Sygnały kierownika (sygnały 1–3 wysyłane do technika IT danego stanowiska):
- **sygnał 1** – zamknięcie wskazanego stanowiska naprawy; trwająca naprawa zostaje dokończona, oczekujące komputery w miarę możliwości są przekierowane na inne stanowiska,
- **sygnał 2** – przyspieszenie napraw na stanowisku o 50% (tylko z trybu normalnego, kolejna próba jest ignorowana),
- **sygnał 3** – przywrócenie normalnego czasu napraw (tylko po wcześniejszym sygnale 2),
- **sygnał 4** – pożar: wszyscy przerywają pracę i opuszczają serwis.

Parametry wejściowe (walidowane przy starcie; przy niepoprawnej wartości wyświetlany jest komunikat i program kończy działanie):
- **T<sub>p</sub>, T<sub>k</sub>** *(t_open, t_close)* – godziny otwarcia i zamknięcia serwisu (0–24, T<sub>p</sub> < T<sub>k</sub>),
- **T1** *(t_wait_to_open_max)* – maksymalny czas do otwarcia, przy którym klient czeka w kolejce (> 0),
- **K1** *(desk2_open_threshold)* – próg otwarcia drugiego stanowiska obsługi (K1 ≥ 4),
- **limit roboczogodzin** *(work_hours_limit)* – dzienny limit dla stanowisk 1–4 (> 0),
- **liczba klientów** *(client_count)* – liczba procesów klientów (> 0, nie większa niż dopuszczalny limit procesów użytkownika),
- **prędkość** *(speed)* – przyspieszenie symulacji, wszystkie czasy dzielone przez prędkość (> 0, domyślnie 1.0 = czas rzeczywisty).

Programy: kierownik, pracownik serwisu, technik IT, kasjer, klient – osobne procesy (`fork()` + `exec()`), komunikacja i synchronizacja mechanizmami IPC. Przebieg symulacji zapisywany w pliku logu.

## Testy

Testy uruchamiane z dużą wartością prędkości – każdy trwa maksymalnie kilka sekund.

| # | Cel | Scenariusz | Oczekiwany wynik |
|---|-----|-----------|------------------|
| 1 | Brak zakleszczeń przy obciążeniu | Bardzo duża liczba klientów w krótkim czasie | Symulacja kończy się poprawnie; każdy klient obsłużony lub odrzucony; brak procesów zombie; nie przekroczono limitu procesów |
| 2 | Brak aktywnego czekania | Serwis bez klientów | Procesy oczekujące nie zużywają czasu CPU (zablokowane na mechanizmach synchronizacji) |
| 3 | Usuwanie zasobów IPC | Normalne zakończenie symulacji | Wszystkie semafory, kolejki komunikatów i segmenty pamięci dzielonej usunięte (`ipcs`) |
| 4 | Spójność danych współdzielonych | Wiele równoczesnych napraw zużywających limit roboczogodzin | Suma zużytego czasu z logów zgodna ze stanem licznika; limit nigdy nie przekroczony |
| 5 | Reguła marki Y | Y przychodzi, gdy w kolejce jest U, oraz gdy U nie ma | W pierwszym przypadku Y odrzucony, w drugim przyjęty |
| 6 | Odrzucanie nieobsługiwanych marek | Klienci z markami spoza A, E, I, O, U, Y | Wszyscy odrzuceni, żaden komputer nie trafia na stanowisko |
| 7 | Drugie stanowisko obsługi | Kolejka rośnie powyżej K1, potem maleje do ≤ 4 | Drugie stanowisko otwiera się i zamyka zgodnie z regułami; klienci z zamykanej kolejki obsłużeni |
| 8 | Sygnał 1 | Zamknięcie stanowiska w trakcie naprawy z oczekującymi komputerami | Bieżąca naprawa dokończona, stanowisko zamknięte, oczekujące komputery przekierowane (jeśli to możliwe) |
| 9 | Sygnały 2 i 3 | Sygnał 2 dwukrotnie, sygnał 3 bez i po sygnale 2 | Czas naprawy skrócony o 50% tylko raz; sygnał 3 bez wcześniejszego 2 ignorowany, po nim przywraca czas |
| 10 | Sygnał 4 (pożar) | Sygnał 4 w trakcie pracy serwisu | Wszystkie procesy kończą się niezwłocznie; brak zombie i procesów osieroconych; zasoby IPC usunięte |
