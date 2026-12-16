# GameZone — portal gamingowy (Lab. 5–6 ADI)

Projekt statyczny w czystym HTML, CSS i JavaScript. Działa bez npm, frameworka i serwera aplikacji. Dane są demonstracyjne, a ilustracje pochodzą z przekazanego podglądu GameZone (wycięte fragmenty ilustracji, nie oficjalne materiały prasowe). Przed publiczną publikacją upewnij się, że możesz je wykorzystywać lub zastąp własnymi.

## Uruchomienie lokalne

Rozpakuj ZIP. Otwórz `index.html` w przeglądarce albo w VS Code otwórz folder i użyj Live Server. Alternatywnie w terminalu w katalogu projektu: `python -m http.server 8000`, a w przeglądarce `http://localhost:8000`.

## Publikacja na GitHub Pages

1. Utwórz repozytorium (np. `GameZone`) na GitHub. W darmowym koncie najprościej wybrać Public.
2. W repozytorium wybierz Add file → Upload files. Wgraj **zawartość folderu GameZone** (nie sam ZIP ani zewnętrzny folder). `index.html` musi znajdować się w katalogu głównym repozytorium, razem z `css`, `js`, `assets` i `.nojekyll`.
3. Zatwierdź Commit changes na gałęzi `main`.
4. Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save.
5. Gdy publikacja się zakończy, otwórz adres wskazany w Settings → Pages. Zwykle: `https://NAZWA-UZYTKOWNIKA.github.io/GameZone/`.

Wszystkie odnośniki są względne, dlatego działają także pod adresem projektu z nazwą repozytorium. Nie zmieniaj nazw plików lub folderów bez aktualizacji odnośników.

## Struktura plików

- `index.html` – strona główna (slider, aktualności, recenzje, ranking, kategorie).
- `aktualnosci.html`, `recenzje.html`, `poradniki.html` – listy artykułów z filtrami, wyszukiwaniem i sortowaniem.
- `artykul.html?id=cyberpunk` – szablon artykułu, obsługuje osiem tekstów według identyfikatora.
- `gry.html`, `gra.html?id=elden` – katalog i karty pięciu gier.
- `szukaj.html?q=elden` – wyniki wyszukiwania.
- `kontakt.html` – formularz demonstracyjny (walidacja, bez rzeczywistej wysyłki).
- `dokumentacja.html` – struktura witryny, trzy makiety, legendy, charakterystyka i założenia analityczne. Przycisk drukowania pozwala zapisać dokumentację jako PDF z przeglądarki.
- `css/style.css` – cała kolorystyka, układ, responsywność i style makiet.
- `js/data.js` – dane artykułów i gier. Tutaj zmieniasz tytuły, daty, treści, obrazy, kategorie, oceny i ranking. Pole `featured:true` dodaje artykuł do slidera. Zachowuj unikalne `id` i zgodne `game`.
- `js/app.js` – wspólne menu, stopka, generowanie widoków, slider, filtry i obsługa formularza.
- `assets/img/` – lokalne grafiki WebP. Nazwy plików odpowiadają wartościom `image` w danych (bez rozszerzenia).
- `.nojekyll` – wyłączenie przetwarzania Jekyll dla prostego projektu statycznego.

## Co edytować?

Aby dodać artykuł, skopiuj obiekt artykułu w `js/data.js`, zmień jego `id`, tytuł, treść, metadane, `type` (aktualnosci/recenzje/poradniki) i `game`. Dodaj grafikę WebP do `assets/img/`, jeśli potrzebujesz nowej. Zaktualizuj liczbę widoków i strukturę w dokumentacji. Kolory są na początku `css/style.css` w `:root`.

## Ograniczenia

Nie ma backendu, rzeczywistych kont użytkowników, systemu publikacji, prawdziwego rankingu popularności, formularza wysyłającego e-maile ani rzeczywistego Google Analytics. Strona jest działającym prototypem na danych przykładowych. Projekt nie jest opublikowany automatycznie na Twoim GitHubie. Jeżeli laboratorium zabrania AI, nie oddawaj wygenerowanego kodu jako własnej pracy bez zgody prowadzącej.
