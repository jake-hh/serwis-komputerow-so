# Notatki – projekt 6

## Terminy
- oddanie: prezentacja u prowadzącego, potem raport PDF + źródła → Moodle „Projekt” **do 22.01.2027** (−1%/dzień)

## Wymagania obowiązkowe (pkt 4.1)
- C/C++, kompiluje się i działa na `torus.uck.pk.edu.pl` – sprawdzić `gcc`, `make` wcześniej
- `fork()` + `exec()` obowiązkowo, bez centralizacji
- bez busy waiting
- `perror()` + `errno` przy każdym syscallu
- walidacja inputu użytkownika (np. max liczba procesów) → komunikat
- minimalne prawa do IPC (np. `0600`)
- sprzątanie IPC na końcu (też po pożarze/SIGINT)

## Punktacja
- 10% zgodność z opisem
- 20% testy (każdy 1/N)
- 20% 4 konstrukcje × 5%: procesy, synchronizacja, ≥2 mechanizmy IPC, ≥2 sygnały, obsługa błędów, własne moduły
- 10% extra: kolorowy terminal, epoll, non-blocking itp.
- 40% czytelność/dokumentacja + **regularne commity**

## Decyzje
- IPC: System V (`semget`, `msgget`, `shmget`) – zgodne z listą w pkt 5.2
- build: własny `Makefile` (`make`, `make test`, `make test T=05`, `make clean` + `ipcrm`)
- flaga `--speed <float>` (domyślnie 1.0 = real time) – skaluje wszystkie czasy; testy na dużym speed → max kilka sekund
- inne parametry jako zwykła konfiguracja: `-n` klienci, `--seed`, ewent. `--clients-file` (wymuszone scenariusze)
- **bez trybu `--test`** – testujemy prod binarki
- asserty `assert()` w kodzie + opcjonalnie `tests/unit` dla czystej logiki (cennik, wybór kolejki, marka→stanowisko)

## Struktura testów
```
tests/
  lib.sh            # start_sim, wait_end, assert_no_zombies, assert_ipc_clean, pass/fail
  run_all.sh        # wszystkie test_*.sh, podsumowanie, exit code
  test_01_load.sh ... test_10_fire.sh
  scenarios/        # pliki wejściowe
```
- każdy test sprząta przez `trap`
- weryfikacja: grep logów, `ipcs`, `ps -o stat` (zombie), `top -b -n1` / `ps -o time` (CPU)

## Logi
- stały format: `[czas] [PID] [rola] ZDARZENIE ...` – parsowalne przez testy
- zapis przez `open()`/`write()` (link w raporcie do pkt 5.2a)

## Środowisko / wskazówki
- flagi kompilacji: `-Wall -Wextra -std=c11 -pthread`; debug: `-g -fsanitize=address,undefined`
- przykładowy kod prowadzącego na torusie: `/home/inf-prac/wojtas.jan/Dydaktyka/SO/Projekty/` (np. `SYGNALY`, `PROCESY`) – skopiować, podejrzeć styl
- Mac: System V IPC ma niskie domyślne limity (np. rozmiar kolejki komunikatów) i drobne różnice vs Linux → ostateczne testy na torusie

## Raport (na koniec)
- krótko: założenia, opis kodu, co działa, problemy, extra, problemy z testami
- szczegółowy opis testów + polecenia uruchomienia
- permalinki GitHub do każdej użytej funkcji z pkt 5.2

