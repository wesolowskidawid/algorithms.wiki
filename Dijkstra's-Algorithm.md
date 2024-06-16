### Algorytm Dijkstry

Link: [Algorytm Dijkstry](https://github.com/wesolowskidawid/algorithms/blob/main/dijkstra.py)

Algorytm Dijkstry służy do znajdowania najkrótszych ścieżek w grafie z wagami nieujemnymi, zaczynając od danego wierzchołka (źródła). Działa w następujący sposób:

1. **Inicjalizacja**: Ustalamy początkowy wierzchołek źródłowy oraz tablicę `dist`, gdzie `dist[v]` oznacza najkrótszą znaną odległość od wierzchołka źródłowego do wierzchołka `v`. Początkowo wszystkie `dist[v]` ustawiamy na nieskończoność, a `dist[źródło]` na 0.

2. **Relaksacja krawędzi**: Powtarzamy następujący proces:
   - Wybieramy wierzchołek `u` z nieodwiedzonych wierzchołków, który ma najmniejszą wartość `dist[u]`.
   - Dla każdej krawędzi wychodzącej z `u` do wierzchołka `v`, jeśli odległość z `źródła` do `u` plus waga krawędzi do `v` jest mniejsza niż obecna wartość `dist[v]`, aktualizujemy `dist[v]`.

3. **Zakończenie**: Algorytm kończy działanie, gdy wszystkie wierzchołki zostaną odwiedzone lub gdy nie ma już wierzchołków do odwiedzenia.

### Złożoność obliczeniowa:

Złożoność czasowa algorytmu Dijkstry w tej implementacji wynosi `O((V + E) log V)`, gdzie `V` to liczba wierzchołków, a `E` to liczba krawędzi. Kolejka priorytetowa (`heapq`) zapewnia, że operacje dodawania i usuwania są wykonywane w czasie logarytmicznym względem liczby wierzchołków.
![odl](https://github.com/wesolowskidawid/algorithms/assets/144620020/bdf067cc-567c-4cb6-a430-3459278a06b5)

Implementacja ta działa dla grafów nieskierowanych z wagami nieujemnymi. W przypadku grafów skierowanych, konieczna jest modyfikacja linii odpowiedzialnej za dodanie krawędzi (`self.adjacency_list[u].append((v, weight))`) oraz brak dodawania krawędzi w drugą stronę.

### Przykład działania algorytmu:
![dijkstra](https://github.com/wesolowskidawid/algorithms/assets/144620020/f8e327bb-3980-48bc-b868-27483b00a333)

