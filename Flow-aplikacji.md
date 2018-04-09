# Aplikacja w podstawowym scenariuszu (najprostrzym, możliwym do napisania podczas hackatonu) miałaby działać wg. schematu:

1. Podajemy nazwę firmy która nas interesuje (w którą chcemy zainwestować)
2. Podajemy zakres dat w obrębie których chcemy dokonać analizy (domyślnie ostatnie półrocze)
3. Podajemy portale społecznościowe które chcemy obsługiwać
4. System przeszukuje portale łącząc się poprzez API, pobiera informacje na podstawie wprowadzonych parametrów (pobiera tylko te wpisy które posiadają wzmiance o podanej firmie)
5. Dokonywana jest analiza językowa na podstawie której można określić, czy komentarz na temat danej firmy jest pozytywny, czy nie (w przypadku Facebooka można dodać sprawdzanie liczby likeów)
6. Tworzony jest wykres trendu, gdzie widoczna będzie popularność firmy w czasie

## Scenariusz rozszerzony I
1. a) System posiada nauczony model określający czy dane słowo jest nazwą firmy
   b) System crawluje sieć w poszukiwaniu słów będących nazwami firm
   c) Lista wyszukanych nazw firm podawana jest jako input do dalszych operacji
4. a) Wyszukiwanie następuje na podstawie określonej wcześniej listy nazw firm

## Scenariusz rozszerzony II
6. a) Na wykresie widoczne są miejsca, gdzie nastąpiła drastyczna zmiana trendu
   b) Wykres pozwala na wyświetlenie linków w postaci tooltipu, któreprowadzą do komentarzy które powstały w 
      okresach czasu określonych w pkt. 6. b)

## Scenariusz rozszerzony III
2. a) Wyszukiwanie następuje w podanych okresie jednak dzięki zastosowaniu szeregów czasowych możliwe jest określenie wpływu na popularność danej firmy, wydarzeń które miały miejsce w przeszłośći

## Scenariusz roszczeony IV
6. a) Dodanie regresji liniowej w celu prognozowania populaności danej formy w przyszłości

## Scenariusz rozszerzony V
4. a) System przeszukuje strony internetowe związane z daną firmą w celu znalezienia produktów które oferuje dana firma, dzięki temu można dokładniej określić jaki wpływ na popularność firmy miało wprowadzenie konkretnego produktu