Aby zaimplementować algorytm Dijkstry w Pythonie i wizualizować jego działanie w konsoli, najpierw omówimy teorię algorytmu, a następnie przejdziemy do kodu.

### Algorytm Dijkstry

Algorytm Dijkstry służy do znajdowania najkrótszych ścieżek w grafie z wagami nieujemnymi, zaczynając od danego wierzchołka (źródła). Działa w następujący sposób:

1. **Inicjalizacja**: Ustalamy początkowy wierzchołek źródłowy oraz tablicę `dist`, gdzie `dist[v]` oznacza najkrótszą znaną odległość od wierzchołka źródłowego do wierzchołka `v`. Początkowo wszystkie `dist[v]` ustawiamy na nieskończoność, a `dist[źródło]` na 0.

2. **Relaksacja krawędzi**: Powtarzamy następujący proces:
   - Wybieramy wierzchołek `u` z nieodwiedzonych wierzchołków, który ma najmniejszą wartość `dist[u]`.
   - Dla każdej krawędzi wychodzącej z `u` do wierzchołka `v`, jeśli odległość z `źródła` do `u` plus waga krawędzi do `v` jest mniejsza niż obecna wartość `dist[v]`, aktualizujemy `dist[v]`.

3. **Zakończenie**: Algorytm kończy działanie, gdy wszystkie wierzchołki zostaną odwiedzone lub gdy nie ma już wierzchołków do odwiedzenia.

### Implementacja w Pythonie z wizualizacją w konsoli

Poniżej znajduje się implementacja algorytmu Dijkstry wraz z prostą wizualizacją w konsoli. Do wizualizacji użyjemy klasycznej notacji z użyciem znaków ASCII, co pomoże zobrazować, jak algorytm wybiera najkrótsze ścieżki.

```python
import heapq
import sys

class Graph:
    def __init__(self, vertices):
        self.vertices = vertices
        self.adjacency_list = {v: [] for v in range(vertices)}

    def add_edge(self, u, v, weight):
        self.adjacency_list[u].append((v, weight))
        self.adjacency_list[v].append((u, weight))  # for undirected graph

    def dijkstra(self, source):
        dist = [float('inf')] * self.vertices
        dist[source] = 0
        priority_queue = [(0, source)]  # (distance, vertex)
        visited = set()

        while priority_queue:
            current_dist, u = heapq.heappop(priority_queue)

            if u in visited:
                continue

            visited.add(u)

            for v, weight in self.adjacency_list[u]:
                if v not in visited:
                    new_dist = current_dist + weight
                    if new_dist < dist[v]:
                        dist[v] = new_dist
                        heapq.heappush(priority_queue, (new_dist, v))

            # Visualization (print current state of dist array)
            print(f"Step: Visiting node {u}")
            print("Current distances:", dist)
            print("")

        return dist

# Example usage:
if __name__ == "__main__":
    # Example graph
    g = Graph(5)
    g.add_edge(0, 1, 4)
    g.add_edge(0, 2, 1)
    g.add_edge(1, 2, 2)
    g.add_edge(1, 3, 5)
    g.add_edge(2, 3, 2)
    g.add_edge(2, 4, 4)
    g.add_edge(3, 4, 1)

    source = 0
    shortest_distances = g.dijkstra(source)
    print("Shortest distances from source vertex", source)
    for i in range(len(shortest_distances)):
        print(f"To vertex {i}: {shortest_distances[i]}")
```

### Wyjaśnienie kodu:

- **Klasa `Graph`**: Przechowuje listę sąsiedztwa grafu oraz metody do dodawania krawędzi.
- **Metoda `dijkstra`**: Implementuje algorytm Dijkstry. Wykorzystuje kolejkę priorytetową (`heapq`) do efektywnego pobierania wierzchołków o najmniejszej odległości.
- **Wizualizacja**: Po każdej iteracji w pętli algorytmu wypisuje aktualne odległości `dist`, aby pokazać, jak zmieniają się w trakcie działania algorytmu.

### Złożoność obliczeniowa:

Złożoność czasowa algorytmu Dijkstry w tej implementacji wynosi `O((V + E) log V)`, gdzie `V` to liczba wierzchołków, a `E` to liczba krawędzi. Kolejka priorytetowa (`heapq`) zapewnia, że operacje dodawania i usuwania są wykonywane w czasie logarytmicznym względem liczby wierzchołków.

Implementacja ta działa dla grafów nieskierowanych z wagami nieujemnymi. W przypadku grafów skierowanych, konieczna jest modyfikacja linii odpowiedzialnej za dodanie krawędzi (`self.adjacency_list[u].append((v, weight))`) oraz brak dodawania krawędzi w drugą stronę.