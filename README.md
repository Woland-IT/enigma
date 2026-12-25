# Wzory Koszulek (Enigma)

Prosta galeria wzorów na koszulki dla dziecka.

## Jak uruchomić

1. Repo jest już publiczne: https://github.com/Woland-IT/enigma
2. Włącz GitHub Pages (Settings → Pages → Deploy from branch → main / root).
3. Strona będzie dostępna pod adresem `https://woland-it.github.io/enigma/`

## Upload z przeglądarki (tylko dziecko)

1. Na GitHubie utwórz **Fine-grained Personal Access Token**:
   - Settings → Developer settings → Personal access tokens → Fine-grained tokens
   - Repository access: Only select repositories → wybierz `enigma`
   - Permissions: **Contents → Read and write**
2. Na stronie `/dodaj.html` wklej token (zapisze się tylko w tej przeglądarce).
3. Dziecko może wrzucać wzory. Nikt inny bez tokena nie może.

## Upload z folderu na komputerze (alternatywa)

1. Zainstaluj **GitHub Desktop**.
2. Sklonuj repo na komputer dziecka.
3. Wrzuć plik do folderu `images/`.
4. Ręcznie dopisz wpis do `designs.json` albo po prostu zrób commit + push.

## Reakcje (lajki/emotki)

Działają lokalnie w przeglądarce (localStorage). Każdy widzi swoje własne liczniki.

## Podgląd na kolorach

Na stronie głównej klikasz kolorowe kółka – koszulka zmienia kolor, a wzór zostaje na wierzchu.
