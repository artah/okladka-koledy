# Okładka kolędy · Mafia AI

Ten skill do Codexa tworzy kwadratowe okładki kolęd i piosenek świątecznych. Wystarczy podać tytuł. Codex dobierze scenę, wykorzysta dołączone wzorce i zapisze okładkę PNG oraz tekst polecenia użytego do jej wygenerowania.

## Instalacja w Codexie

Potrzebujesz Codexa z dostępem do generowania obrazów. Skopiuj poniższe polecenie do rozmowy z Codexem i wyślij.

```text
Użyj $skill-installer i zainstaluj dla mnie skill z https://github.com/artah/okladka-koledy/tree/main/skills/okladka-koledy
```

Po potwierdzeniu instalacji otwórz nową rozmowę w projekcie, w którym chcesz zapisać okładkę. Jeśli Codex nie widzi jeszcze skilla, uruchom go ponownie.

## Pierwsza okładka

```text
Użyj $okladka-koledy i zrób mi okładkę kolędy „Cicha noc”.
```

Możesz też opisać własną scenę. Wybierz jeden gest, który dobrze widać nawet na małej okładce.

```text
Użyj $okladka-koledy. Stwórz świecką okładkę piosenki „Super święta”. Dziewczynka zakłada szczeniakowi czerwoną czapkę z pomponem. Umieść grawer na drewnianych sankach.
```

Gotowe pliki znajdziesz domyślnie w `output/imagegen/` w swoim projekcie. Jeśli chcesz poprawić szczegół, wskaż wygenerowany obraz i opisz zmianę, np. „Powiększ tylko tytuł. Zachowaj postacie, światło i grawer”.

## Wzór serii

<img src="skills/okladka-koledy/assets/lulajze-jezuniu.png" width="420" alt="Lulajże Jezuniu. Miniaturowa Maryja poprawia kocyk śpiącego Dzieciątka. Na drewnianym żłóbku widać grawer mafiaAI.pl.">

[Instrukcja skilla](skills/okladka-koledy/SKILL.md) opisuje kompozycję, materiały i sposób sprawdzania napisów. W [folderze wzorców](skills/okladka-koledy/assets) znajdziesz okładkę, kontur logo mafiaAI.pl i próbkę faktur. Instalator pobiera je razem ze skillem.
