# IDIOTEQ Feed Digest

Co 30 minut sprawdza feedy i wysyla maila w stylu Feedly ze WSZYSTKIMI
nowymi wpisami (Feedly OPML + extra_feeds.txt); zero nowych wpisow = brak
maila. Dziala na GitHub Actions, niezaleznie od komputera. Nic nie gubi:
stan wyslanych ID w `seen.json`.

## Pliki
- `feeds.opml` — eksport z Feedly (zrodlo feedow)
- `extra_feeds.txt` — recznie dodane RSS (KATEGORIA | NAZWA | URL)
- `digest.py` — logika: pobierz -> wykryj nowe -> mail -> zapisz stan
- `.github/workflows/digest.yml` — tylko `workflow_dispatch`; wbudowany cron
  usuniety w `20bff0b` (kolidowal). Jedynym wyzwalaczem jest zewnetrzny
  pinger cron-job.org co 30 min (+ reczny Run workflow). Nazwa workflow
  "hourly digest" jest historyczna.
- `seen.json` — tworzony automatycznie po 1. runie
- `.github/workflows/smtp-diagnostics.yml` — "IDIOTEQ SMTP diagnostics (no mail)",
  TYLKO reczne uruchomienie (`workflow_dispatch`, brak crona, `permissions: {}`).
  Sprawdza format sekretow (PASS/FAIL), TLS i samo logowanie SMTP na 465 i 587;
  nie wysyla maila, nie czyta/nie zapisuje plikow repo, nie wypisuje sekretow.
  Zachowany na przyszle awarie (`98301ef`). Wspolna grupa `concurrency: digest`
  = nie koliduje z produkcja (czeka w kolejce).

## Status (2026-12-18 19:06Z)
DZIALA. Ostatni run produkcyjny #8458 SUCCESS (`83d5339`). Incydent SMTP z
2026-12-17/18 zamkniety (sekcja "Incydenty").

## Harmonogram i wykrywanie bledow (stan 2026-11-15)
- Rzeczywisty rytm: historia runow GitHub Actions z 2026-11-15 pokazuje
  `workflow_dispatch` o :00 i :30 kazdej godziny; ostatnie 300 runow:
  299 `success`, 1 `startup_failure`.
- Nieudany run jest widoczny jako czerwony w zakladce Actions (np. blad SMTP
  albo
  zapis `seen.json` nie przejdzie po 5 probach). Bledy pojedynczych feedow
  nie przerywaja runu — trafiaja tylko do stopki "Sanity check" w mailu.
- Brak runow (np. pinger cron-job.org przestanie dzialac) NIE jest niczym
  wykrywany: repo nie ma wlasnego crona ani kontroli "dead man". Brak maila
  nie jest sygnalem bledu, bo zero nowych wpisow tez oznacza brak maila.
- Powiadomienia GitHub o nieudanych runach docieraja (potwierdzone przy
  incydencie IDQ-2026-12-17-01, 2026-12-18).
- TO_VERIFY: czy ktokolwiek dostaje powiadomienia o bledach wywolan po stronie
  cron-job.org.
- TO_VERIFY: czy maile digestu (nadawca = odbiorca = skrzynka redakcji)
  trafiaja pod etykiete Gmail DIGEST i mieszaja sie tam z inna poczta.
  Hipoteza z audytu 2026-08-31, niepotwierdzona; etykiet nie ustawia to repo.

## Sekrety (Settings -> Secrets and variables -> Actions)
- `MAIL_USER` = www.idioteq.com@gmail.com
- `MAIL_PASS` = App Password Gmaila (16 znakow, bez spacji); obecne haslo
  aplikacji: `idioteq-digest-2026-12` (od 2026-12-18)
- `MAIL_TO`   = www.idioteq.com@gmail.com

## Kontrola SMTP po kazdej zmianie glownego hasla Google (OBOWIAZKOWA)
Zmiana hasla konta www.idioteq.com@gmail.com automatycznie uniewaznia
WSZYSTKIE hasla aplikacji, a Digest przestaje wysylac od najblizszego runu.
1. Zaraz po zmianie hasla: zalogowany jako www.idioteq.com@gmail.com otworz
   https://myaccount.google.com/apppasswords (jesli strona pisze "niedostepne",
   najpierw sprawdz, czy wlaczona jest weryfikacja dwuetapowa).
2. Utworz NOWE haslo aplikacji o nazwie `idioteq-digest-RRRR-MM`. Nie usuwaj
   hasel aplikacji innych systemow IDIOTEQ.
3. Wklej 16 znakow bez spacji tylko do
   https://github.com/s314ryt/idioteq-digest/settings/secrets/actions/MAIL_PASS
   (nie wysylaj go czatem/mailem, nie zapisuj w plikach).
4. Actions -> "IDIOTEQ SMTP diagnostics (no mail)" -> Run workflow. Oczekiwane:
   `PORT 465 AUTH PASS (SMTP 235)`. Wynik FAIL = nie generuj kolejnych hasel
   w ciemno, tylko diagnozuj (patrz incydent ponizej).
5. Sprawdz najblizszy automatyczny run digestu (:00/:30): `success`, w logu
   `Wyslano N wpisow.` i commit `update seen state [skip ci]`.
6. To samo konto ma tez inne integracje (raport tygodniowy / Apps Script w
   repo idioteq-weekly-email): po zmianie hasla sprawdz, czy nie wymagaja
   ponownej autoryzacji.

Uwaga diagnostyczna: Gmail na bledne dane logowania odpowiada obecnie
zerwaniem polaczenia (`SMTPServerDisconnected: Connection unexpectedly
closed`) zamiast `535 BadCredentials`. Test z 2026-12-18 (ten sam wynik dla
nieistniejacego konta z innego IP) wskazuje na odrzucenie danych logowania,
ale NIE wyklucza definitywnie blokady IP.

## Incydenty

### IDQ-2026-12-17-01 | 2026-12-17/18: brak digestow przez 24 h (ZAMKNIETY 2026-12-18)
- Skutek: 48 nieudanych runow, #8410 (2026-12-17 19:00Z) do #8457
  (2026-12-18 18:30Z). `seen.json` nie byl aktualizowany przy bledzie;
  odzyskanie 388 wpisow potwierdzone, kompletnosc odzyskania NIE zostala
  zweryfikowana.
- Przyczyna: zmiana glownego hasla Google 2026-12-17 o 19:46 (PL) uniewaznila
  haslo aplikacji w `MAIL_PASS`. Podmiana sekretu 2026-12-18 o 09:30Z nie
  pomogla: wpisana wartosc nie byla waznym haslem aplikacji tego konta.
- Diagnostyka: logi produkcji pokazywaly od 1. awarii ten sam blad AUTH
  (`SMTPServerDisconnected`). Workflow `smtp-diagnostics.yml` (#1):
  MAIL_USER PASS, format MAIL_PASS PASS, TLS OK, AUTH FAIL na 465 i 587. Probe
  z nieistniejacym kontem z innego IP dala ten sam wynik, co wskazuje na
  odrzucenie danych logowania; test nie wykluczyl definitywnie blokady IP.
- Naprawa: Owner wygenerowal nowe haslo aplikacji `idioteq-digest-2026-12`
  i wkleil je do `MAIL_PASS` (2026-12-18 18:46Z). Diagnostyka #2: AUTH PASS
  (SMTP 235) na 465 i 587.
- Potwierdzenie produkcyjne: run #8458 (2026-12-18 19:00Z, automatyczny
  cron-job.org) SUCCESS, `Wyslano 388 wpisow.` (zalegly digest), stan zapisany
  w commicie `83d5339`. Dostarczenie wiadomosci do Gmaila potwierdzone
  niezaleznie.
- Learnings:
  1. Kazda zmiana hasla Google = obowiazkowa procedura z sekcji wyzej.
  2. `SMTPServerDisconnected` przy AUTH wskazuje zwykle na odrzucone dane
     logowania, ale sam nie wyklucza blokady IP.
  3. Kontrola formatu sekretu (16 znakow) nie dowodzi, ze to wazne haslo
     aplikacji wlasciwego konta. Rozstrzyga tylko workflow diagnostyczny.
  4. Haslo aplikacji generuje Owner w oknie zalogowanym na konto idioteq. Ani
     haslo konta, ani haslo aplikacji nie przechodza przez czat ani logi.
  5. Awaria trwala okolo 24 h, choc zostala zgloszona wczesniej:
     powiadomienia GitHub o nieudanych runach docieraly. Czas trwania wynikal
     z diagnozy i naprawy, nie z braku wykrycia.

## Pierwszy run
Seeduje stan (oznacza obecne wpisy jako widziane) i NIE wysyla maila.
Kolejne runy wysylaja tylko nowe. Reczny test: zakladka Actions -> Run workflow.

## Dodanie nowego RSS
Dopisz linie do `extra_feeds.txt`. Dla kanalu YouTube RSS to:
`https://www.youtube.com/feeds/videos.xml?channel_id=UCxxxx`
