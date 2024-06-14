# Cykl Eulera - algorytm ze stosem

Link: [Cykl Eulera](https://github.com/wesolowskidawid/algorithms/blob/main/eulerian_cycle.py)

## Kroki:
1. Sprawdź, czy wszystkie wierzchołki mają parzysty stopień. Jeśli nie, cykl Eulera nie istnieje.
2. Stwórz stos do śledzenia ścieżki cyklu Eulera
3. Stwórz listę, która będzie przechowywać kolejność odwiedzania wierzchołków
3. Główna pętla algorytmu:
  - Wybieramy dowolny wierzchołek startowy
  - Dopóki istnieją krawędzie w grafie:
    - Rozpoczynamy od bieżącego wierzchołka.
    - Wybieramy sąsiada tego wierzchołka, dodajemy bieżący wierzchołek na stos i usuwamy odpowiednią krawędź.
    - Przechodzimy do wybranego sąsiada.
    - Jeśli wierzchołek nie ma sąsiadów, dodajemy go do listy jako część cyklu Eulera.
    - Jeśli stos jest niepusty, pobieramy wierzchołek ze stosu i ustawiamy go jako bieżący.
4. Lista zawiera cykl Eulera