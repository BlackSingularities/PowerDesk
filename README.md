<!-- header:start -->
<h1 align="center">PowerDesk</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/powerdesk"><img src="docs/readme/icon.png" alt="PowerDesk" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Pulpit, pasek zadań, menu Start i menedżer plików dla Windows 10 i 11 w jednym natywnym programie.</strong><br>
  <em>Desktop, taskbar, Start menu and file manager for Windows 10 and 11 in one native program.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/powerdesk"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/PowerDesk?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Windows 10+" src="https://img.shields.io/badge/Windows-10%2B-0078D4">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="Widok Komputer: procesor, pamięć, dyski, foldery i narzędzia systemu" width="860">
</p>
<!-- header:end -->

Pulpit, pasek zadań, menu Start i menedżer plików dla Windows 10/11 w jednym programie – natywnie
w Rust + Slint, bez przeglądarki w środku. Zastępuje Eksplorator Windows (także jako powłoka po
zalogowaniu) i wcześniejszą aplikację OpenFilePower.

## Najważniejsze

- **Menedżer plików:** karty i dwa panele, lista / siatka / galeria, podgląd (zdjęcia, wideo, PDF, dokumenty,
  kod, SVG, czcionki, modele 3D, Markdown), operacje w tle z cofaniem, archiwa, porównywanie folderów,
  synchronizacja, analiza miejsca, terminal.
- **Pulpit:** ikony, tapety (z Windows, pokaz slajdów, zdjęcie dnia), widżety, strefy okien (Shift przy przeciąganiu).
- **Pasek zadań:** okna z podglądami, przypięte programy, zasobnik (sieć, głośność, bateria, ikony programów),
  centrum powiadomień, kalendarz, pulpity wirtualne (opcjonalnie).
- **Menu Start:** aplikacje, wyszukiwanie plików i ustawień, kalkulator z jednostkami, kafelki w grupach
  i folderach, widżety w kafelkach.
- **Widżety:** zegar, zegary świata, kalendarz, pogoda, co teraz gra, zdjęcia, przypomnienia, zadania,
  odliczanie, system, dyski, sieć, schowek, kursy walut, notatka.
- **Nakładka (Alt+R):** FPS i czas klatki dowolnego programu (zdarzenia systemowe Windows, bez wstrzykiwania),
  procesor, karta graficzna, pamięć; tryb gry i limit klatek NVIDIA.
- **Bezpieczeństwo:** strażnik przywraca pulpit i pasek Windows po awarii; Shift przy logowaniu – sesja
  z Eksploratorem; dziennik i „Zgłoś problem”.

## Instalacja

Pobierz `PowerDesk-<wersja>.exe` z [Wydań](../../releases) i uruchom – przy pierwszym uruchomieniu
zaproponuje instalację dla bieżącego użytkownika (bez uprawnień administratora). Aktualizuje się sam.
Odinstalowanie: Ustawienia Windows → Aplikacje albo Ustawienia PowerDesk → System – pulpit, pasek
i Eksplorator Windows wracają na miejsce.

## Budowanie

```
cargo build --release -p powerdesk
```

Struktura: `core/` – backend bez interfejsu (pliki, integracja z Windows), `app/` – interfejs Slint
(`app/ui/*.slint`), `docs/` – plan i notatki (`PLAN-POWERDESK.md`, `NASTEPNE-KROKI.md`).

## Licencja

Zobacz [LICENSE](LICENSE).

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/windows.png" alt="PowerDesk – Windows" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/powerdesk">redzikowski.com/portfolio/powerdesk</a></p>
<!-- posters:end -->
