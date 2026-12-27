# Dostępność: CappySlicer

Cel: WCAG 2.2, poziom AA. Wzorzec: cappy-a11y v1.
Ostatni przegląd: 2026-12-27 (axe-core w Chrome, skrypt przechodzący ekran startowy klawiszem Tab, szerokość 320 px czyli powiększenie 400%).

Czytnik ekranu (NVDA) i test ręczny: jeszcze nie wykonane.

Błędy WCAG w axe przed i po poprawkach: 815 → 1. Liczone łącznie na 36 ekranach, po polsku i angielsku, przy 1280 i 320 px. Test automatyczny wykrywa tylko część problemów.

## Spełnione

- [x] Jest link „Przejdź do treści” (2.4.1)
- [x] Język strony zmienia się razem z PL/EN (3.1.1)
- [x] Klawisz Tab na ekranie startowym przechodzi przez 72 elementów i wraca na początek. Każdy ma nazwę (2.1.1, 2.1.2, 4.1.2)
- [x] Sprawdzone okno ma nazwę, przejmuje fokus, zamyka się klawiszem Esc, oddaje fokus przyciskowi (2.4.3, 4.1.2)
- [x] Pola położenia i obrotu mają nazwy, kod G da się przewijać klawiaturą
- [x] Wskazówki i podpisy mają czytelny kontrast w obu wyglądach
- [x] Klawiatura na dalszych ekranach: skrypt przeszedł klawiszem Tab 8 ekranów. Nigdzie się nie zaciął, a każdy element ma nazwę (2.1.1, 2.1.2, 4.1.2)
- [x] Okna: Esc zamyka sprawdzone okno (2.1.2)
- [x] Esc zamyka wybór filamentu także wtedy, gdy kursor jest w wyszukiwarce

## Do zrobienia

- [ ] Test z NVDA i ręczny test klawiaturą.

## Znane ograniczenia

- Ostatnie wskazanie testu to pozycja listy przykładów przycięta przewijaniem.

## Zgłaszanie problemów

Problemy z dostępnością: zakładka Issues w tym repozytorium albo kontakt przez cappysoft.pl.
