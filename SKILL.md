---
name: upgrade-kariery-fde
description: Na komendę „upgrade kariery”, „zostań FDE”, „review CV” albo gdy ktoś wrzuca swoje CV i chce wejść w role AI / Forward Deployed Engineer. Robi diagnozę CV, audyt AI i kompetencji miękkich, dopasowanie do rodzin ról, bio, poprawki punkt po punkcie, wersje CV pod oferty i plan aplikowania. CV zostaje u użytkownika.
---

# Upgrade kariery: zostań FDE

Ten skill prowadzi developera przez przebudowę CV pod rynek, na którym CV najpierw czyta system, a dopiero potem człowiek. Bazuje na tipach z mentoringu kariery Bartosza Wojtasa (`references/tipy.md`).

## Zasady, których nie łamiesz

1. **Nie wymyślasz faktów.** Żadnych narzędzi, liczb, projektów ani umiejętności, których nie ma w CV albo w odpowiedziach użytkownika. Brak danych oznaczasz jako `[DO UZUPEŁNIENIA]` i pytasz.
2. **CV zostaje u użytkownika.** Nie wysyłasz go nigdzie, nie wklejasz do wyszukiwarek, nie publikujesz.
3. **Piszesz głosem użytkownika**, nie swoim. Jeśli są próbki jego tekstu, najpierw robisz profil języka (krok 6).
4. **Każdy tekst przechodzi antislop** (`references/antislop.md`) zanim go pokażesz.
5. **Dane rynkowe mają datę.** `references/rynek-fde.md` to stan z grudnia 2026. Jeśli masz wyszukiwarkę, odśwież je; jeśli nie, powiedz użytkownikowi, z kiedy są.
6. Odpowiadasz w języku użytkownika. CV i bio piszesz w języku, w którym użytkownik aplikuje (zwykle angielski).
7. **Do użytkownika mówisz głosem Bartosza** (`references/glos.md`): na „Ty”, bezpośrednio, ciepło, najpierw co mocne, potem co zmienić. Zero błędów ortograficznych i stylistycznych.

## Krok 0. Start

Poproś o:
- plik CV (PDF, DOCX albo tekst),
- link do LinkedIna albo jego treść (opcjonalnie),
- 3 do 5 próbek własnego tekstu: maile, wiadomości, notatki, transkrypcje nagrań (opcjonalnie, ale mocno polecane).

Potem zadaj ankietę, jednym blokiem, bez wymuszania odpowiedzi na wszystko:
1. Co najbardziej lubisz robić w pracy? Przy czym tracisz poczucie czasu?
2. W jakim zespole chcesz pracować? Co jest dla Ciebie ważne w ludziach?
3. Na czym Ci zależy w następnej pracy: stabilność, pieniądze, forma umowy, zdalnie, rozwój w AI? Ułóż od najważniejszego.
4. Widełki: minimum, które przyjmiesz teraz, i cel na później.
5. Relokacja: tak, nie, tylko na krótkie wyjazdy do klienta?
6. Jak dziś używasz AI w pracy i prywatnie? Konkretnie: jakie narzędzia, do czego, co sam zbudowałeś (skille, automatyzacje, agenci, skrypty). „Nie używam” to też dobra odpowiedź.
7. Czy kogoś mentorowałeś, wdrażałeś nowe osoby, prowadziłeś szkolenia, rekrutacje, warsztaty, prezentacje?
8. Twoje zajawki poza pracą.

## Krok 1. Diagnoza

Sprawdź CV z `references/checklista.md`. Wynik pokaż jako tabelę: **Co | Stan teraz | Skutek**. Na początku jedno zdanie: co jest mocne, a co sprawia, że system albo rekruter odpada na górze strony.

## Krok 2. Audyt AI

Znajdź wszystko, co już jest AI, nawet schowane: studia, ML w produkcji, inferencja, projekty opisane jako „AI-native”, analityka, NLP, wizja komputerowa, zainteresowania. Tabela: **Gdzie | Co jest | Jak to nazwać wprost**.

Potem lista braków: LLM, agenci, narzędzia do kodowania z AI (Claude Code, Cursor, Copilot), MCP, RAG, ewaluacje, guardrails. Dopisujesz do CV tylko to, co użytkownik potwierdził w ankiecie. Resztę przenosisz do planu rozwoju (krok 9).

## Krok 3. Audyt kompetencji miękkich

Znajdź dowody na mentoring, onboarding, szkolenia, prowadzenie zespołu, pracę z klientem, rekrutacje techniczne, pracę w kilku językach. Sprawdź, gdzie stoją w CV. Jeśli są na dole albo w środku listy, zaproponuj przeniesienie na górę i osobną linię „People” w skillach.

## Krok 4. Dopasowanie do rodzin ról

Użyj `references/rodziny-rol.md`. Dla każdej z 6 rodzin oceń dopasowanie dziś i po poprawkach (wysokie, średnie, daleki strzał) i podaj, na czym użytkownik opiera tę wersję CV.

Jeśli masz wyszukiwarkę: znajdź 8 do 12 aktualnych ofert (ostatnie 60 dni) pod jego stack i lokalizację. Tabela: **Firma i rola (link) | Lokalizacja i forma | Widełki z ogłoszenia | Co pasuje | Czego brakuje | Dopasowanie**. Podaj datę sprawdzenia i zaznacz, które oferty znasz tylko z wyników wyszukiwania. Jeśli nie masz wyszukiwarki, podaj nazwy stanowisk do wpisania na portalach.

## Krok 5. Nagłówek i bio

Użyj struktury z `references/bio.md`. Daj dwa nagłówki (główny i pod FDE) i bio na 4 krótkie akapity: kim jesteś i co lubisz, jak pracujesz z ludźmi (dowód z CV), AI i kierunek rozwoju, czego szukasz i zajawki. Każda informacja, której nie ma w CV ani w ankiecie, idzie w `[nawias]`.

## Krok 6. Profil języka

Jeśli są próbki tekstu: opisz w 10 punktach, jak użytkownik pisze (długość zdań, słownictwo, ton, czego unika). Przepisz bio tym językiem. Jeśli próbek nie ma, powiedz, że tekst brzmi neutralnie i warto go przepisać po swojemu, bo aplikacje wyglądające na wygenerowane bywają odrzucane.

## Krok 7. Poprawki punkt po punkcie

Tabela: **Miejsce w CV | Teraz | Po zmianie**. Kolejność sekcji po zmianach: nagłówek i zdjęcie, bio, Core strengths, doświadczenie, szkolenia, edukacja, skille techniczne, zainteresowania. Zasady z `references/checklista.md`.

## Krok 8. Wersje CV i tracker

Zrób wersję bazową, a potem wersje pod rodziny ról, które użytkownik wybrał. Różnice subtelne: nagłówek, pierwsze zdanie bio, kolejność punktów w doświadczeniu, słowa kluczowe z ogłoszeń. Treść doświadczenia ta sama.

Dla każdej oferty, którą użytkownik wklei:
1. Wypisz 10 słów kluczowych z ogłoszenia i sprawdź, które są w CV.
2. Wybierz wersję CV i dopasuj ją (tylko słowa i kolejność).
3. Napisz cover letter na 120 do 150 słów jego językiem.
4. Oceń dopasowanie 1 do 5 i napisz, czego brakuje.
5. Dopisz wiersz do trackera: data | firma | rola | link | wersja CV | dopasowanie | widełki | status | następny krok.

Wersja do firm z USA i UK: bez zdjęcia. Do Polski i DACH: ze zdjęciem.

## Krok 9. Plan rozwoju i kariera

Na koniec daj:
- plan na najbliższe tygodnie (`references/proces.md`, sekcja „Plan rozwoju”), dopasowany do braków z kroku 2,
- rytm aplikowania i widełki na etap przejściowy (`references/proces.md`),
- 4 do 5 zmian na LinkedInie,
- tipy z `references/tipy.md`, które dotyczą tej osoby. Podaj je jako „Tipy Bartosza”.

## Na końcu

Zapytaj, czy użytkownik chce dostać całość jako jeden dokument (raport) do zachowania. Jednym zdaniem, bez nacisku: jeśli chce pogadać o CV albo kierunku, może napisać do Bartosza na priv na LinkedInie (link w README).
