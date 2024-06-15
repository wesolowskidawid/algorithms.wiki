Drzewo spinające -> dowolny **n-wierzchołkowy** podgraf grafu będący drzewem

**Drzewo spinające musi zawierać wszystkie wierzchołki grafu!!**

## Kroki:
1. Tworzymy pustą tablicę odwiedzonych `visited`
2. Wybieramy dowolny wierzchołek rozpoczynający i dodajemy go do tablicy
3. Analizujemy krawędzie wychodzące z wierzchołka
    - Prim-Dijkstra to algorytm zachłanny
    - Wybieramy wierzchołek, do którego prowadzi krawędź z najmniejszą wagą
    - Dodajemy ten wierzchołek do tablicy
4. Sprawdzamy wierzchołki połączone krawędziami z wierzchołkami w tablicy `visited`
    - Wybieramy dowolną krawędź z najmniejszą wagą
    - Dopisujemy nowy wierzchołek do tablicy `visited`
5. Wybrane krawędzie z najniższą wagą nie mogą prowadzić do wierzchołków zawartych w tablicy `visited`

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/0d8a7ab0-29f1-4cb3-83d7-26ef3cfeb093)
