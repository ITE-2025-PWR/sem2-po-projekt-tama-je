Temat: Symulacja ewolucji ryb

Świat symulacji podzielony jest na 3 biomy, w których pasywnie tworzy się różna ilość glonów, każdy o ilości energii zależnym od biomu. Biom przestaje tworzyć nowe glony gdy osiągnie maksimum energii glonów istniejącej jednocześnie w biomie.

W symulacji istnieją 4 rodzaje entities:
- Ryby
- Glony
- Mięso
- Jaja

Celem ryb jest przetrwanie oraz spłodzenie potomstwa. Większość akcji podejmowanych przez ryby posiada koszt energetyczny. Ryby symulują następujące akcje:
- poszukiwanie jedzenia
- jedzenie glonów i jaj (obiektów pasywnych)
- atakowanie innych ryb w celu konsumpcji 
- uciekanie przed drapieżnikami
- znoszenie jaj (samice)
- zapładnianie jaj (samce)

Ryby umierają gdy skończy im się energia, oraz gdy skończą im się punkty zdrowia (HP) w wyniku starcia z inną rybą.

Ryby posiadają cechy, które wpływają na ich zachowanie oraz skuteczność wykonywania danych czynności. Cechy które są pozytywne są obarczone kosztem energetycznym proporcjonalym do wartości cechy. Przykładem cech jest prędkość czy agresywność. Cechy to wartości numeryczne przechowywane w genach, które na początku symulacji są losowe, a później są przekazywane potomstwu.

Jaja zawierają geny przekazane przez matkę. W momencie zapłodnienia przez samca wszystkie cechy są równe (wartość u matki + wartość u ojca)/2 + czynnik losowy. Następnie rodzi się dziecko posiadające te geny. Jeżeli jajo nie zostanie zapłodnione na czas, umiera.

Jaja, glony i mięso to obiekty które mogą być jedzone przez ryby. Glony są tworzone przez biom, mięso powstaje z umarłej ryby lub "przeterminowanego" jaja (posiada resztki energii które ryba miała w momencie śmierci, lub energię jaja w przypadku jaja), a jaja przez samice (posiadają energię przekazaną przez matkę podczas składania). Jaja i glony stoją w miejscu, a mięso opada na dno.

Sterowanie:

Strzałki lewo/prawo: Przyspiesz/zwolnij symulację
Spacja: Pauza
Lewy przycisk myszy: Obserwuj rybę

Wejście:

Można zedytować plik config.properites aby ustawić parametry symulacji

Wyjście:

Program tworzy plik raport.csv

