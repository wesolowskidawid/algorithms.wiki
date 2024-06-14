# Quicksort

Quicksort to efektywny, rekurencyjny algorytm sortowania

Linki:
- [quicksort](https://github.com/wesolowskidawid/algorithms/blob/main/quicksort.py)
- [quicksort with randomized partition](https://github.com/wesolowskidawid/algorithms/blob/main/quicksort_randompartition.py)

***

## Kroki:
1. **Wybór Pivotu**: Wybierz element z tablicy jako pivot. W klasycznej wersji jest to pierwszy element, ale dla poprawy wydajności można wybrać losowy element.
2. **Podział**: Podziel tablicę na dwie części:
    - Elementy mniejsze lub równe pivotowi.
    - Elementy większe od pivotu.
3. **Zamiana Miejscami**: Wewnątrz funkcji podziału, zamień miejscami elementy, aby zagwarantować, że wszystkie elementy po lewej stronie pivotu są mniejsze lub równe, a po prawej są większe.
4. **Rekurencja**: Zastosuj algorytm quicksort na obu podtablicach, powtarzając kroki 1-3, aż każda część będzie miała długość 0 lub 1, co oznacza, że jest posortowana.

## Cechy:
- Średnia złożoność czasowa: 𝑂($n*log n$)
- Najgorsza złożoność czasowa: 𝑂($n^2$) - w tym przypadku używamy Randomized Partition

***

## Randomized Partition:
- Jako pivot ustawiamy losową liczbę z przedziału l,r (granice tablicy podane w funkcji `quicksort(A, l, r)`) -> `i = random.randint(l, r)`
- Zamieniamy miejscami element pierwszy (`A[l]`) oraz element wylosowany (`A[i]`) -> `A[l], A[i] = A[i], A[l]`
- Funkcja zwraca wynik funkcji `Partition(A, l, r)`