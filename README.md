# Connect Four

Gra „Connect Four” w Pythonie z interfejsem Pygame. Gracz gra przeciwko
botowi, wybierając algorytm myślenia bota (minimax lub minimax z przycinaniem alfa-beta).

Można ustawić głębokość przeszukiwania od 1 do 8. Gra pokazuje czas obliczania
ruchu i liczbę odwiedzonych węzłów, co pozwala porównać algorytmy przy tej samej pozycji i głębokości.

## GUI

<img src="connect4.png" width="650" alt="Connect Four GUI">


## Porównanie algorytmów

Najłatwiej jest porównać oba algorytmy na początku gry, wrzucając pierwszy pionek do tej samej kolumny. Poniższa tabela przedstawia liczbę odwiedzonych węzłów po wrzuceniu pierwszego żetonu do środkowej kolumny. 

| Głębokość | Minimax | Minimax + alfa-beta |
|-----------|---------|---------------------|
| 3         | 399     | 245                 |
| 4         | 2800    | 1380                |
| 5         | 19607   | 4954                |

W każdym z przypadków bot wybrał ten sam ruch dla obu algorytmów. Ponadto, przykładowo przy głębokości 5 dzięki przycinaniu alfa-beta odwiedził około 75% mniej węzłów.


## Uruchomienie

Potrzebny jest Python 3. W terminalu, w folderze projektu:

```bash
python -m pip install pygame
python Gui.py
```

Kliknij kolumnę, aby wrzucić pionek. Przyciski po prawej stronie zmieniają algorytm
i głębokość, a przycisk Restart rozpoczyna nową partię.

Przy wysokiej głębokości obliczenia mogą długo trwać. W tym czasie okno
nie reaguje na kliknięcia.

## Testy

Z głównego folderu projektu:

```bash
python -m pip install pytest
python -m pytest
```

Testy sprawdzają zasady gry, wybór ruchów bota, cofanie symulowanych ruchów
oraz zgodność ocen minimaxa i alfa-beta.
