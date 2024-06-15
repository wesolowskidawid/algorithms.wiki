### Drzewa BST

Link: [Drzewa BST](https://github.com/wesolowskidawid/algorithms/blob/main/bst-tree.py)

Rozważmy następujące drzewo BST:

```
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7  13
```

W tym drzewie:
- Węzeł 8 jest korzeniem.
- Lewym dzieckiem węzła 8 jest węzeł 3.
- Prawym dzieckiem węzła 8 jest węzeł 10.

Teraz znajdziemy następnik i poprzednik dla kilku węzłów:

### Przykład 1: Węzeł 3
- **Poprzednik:** Poprzednikiem węzła 3 jest węzeł 1, ponieważ jest to największy węzeł mniejszy od 3.
- **Następnik:** Następnikiem węzła 3 jest węzeł 4, ponieważ jest to najmniejszy węzeł większy od 3.

### Przykład 2: Węzeł 6
- **Poprzednik:** Poprzednikiem węzła 6 jest węzeł 4, ponieważ jest to największy węzeł mniejszy od 6.
- **Następnik:** Następnikiem węzła 6 jest węzeł 7, ponieważ jest to najmniejszy węzeł większy od 6.

### Przykład 3: Węzeł 14
- **Poprzednik:** Poprzednikiem węzła 14 jest węzeł 13, ponieważ jest to największy węzeł mniejszy od 14.
- **Następnik:** Węzeł 14 nie ma następnika, ponieważ jest największym elementem w drzewie.

### Przykład 4: Węzeł 1
- **Poprzednik:** Węzeł 1 nie ma poprzednika, ponieważ jest najmniejszym elementem w drzewie.
- **Następnik:** Następnikiem węzła 1 jest węzeł 3.

Węzeł 10, będący korzeniem prawego poddrzewa, ma następnik węzła 13, a poprzednik węzła 8, natomiast węzeł 8 nie ma ani poprzednika ani następnika

W drzewie BST (Binary Search Tree), najmniejszy i największy element można łatwo zlokalizować, wykonując odpowiednie operacje w drzewie.

### Najmniejszy element:
Najmniejszy element w drzewie BST znajduje się w skrajnie lewym węźle drzewa. W BST właściwość ta wynika z definicji struktury drzewa:

- Rozpoczynamy od korzenia.
- Aby znaleźć najmniejszy element, przechodzimy rekurencyjnie w lewo aż do osiągnięcia węzła, który nie ma lewego dziecka.
- Ten węzeł jest najmniejszym elementem w drzewie.

### Największy element:
Największy element w drzewie BST znajduje się w skrajnie prawym węźle drzewa:

- Zaczynamy od korzenia.
- Aby znaleźć największy element, przechodzimy rekurencyjnie w prawo aż do osiągnięcia węzła, który nie ma prawego dziecka.
- Ten węzeł jest największym elementem w drzewie.

### Przykład na podstawie wcześniejszego drzewa:

```
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7  13
```

- **Najmniejszy element:** Najmniejszym elementem w tym drzewie jest węzeł 1.
- **Największy element:** Największym elementem w tym drzewie jest węzeł 14.

![BST dodawanie-usuwanie](https://github.com/wesolowskidawid/algorithms/assets/144620020/075a6da7-0f0e-4a97-a56a-105b0ec9ca06)

### Poprzednik i następnik: ###
![nastepnik-poprzednik](https://github.com/wesolowskidawid/algorithms/assets/144620020/945e14bc-a1be-4727-9f21-79b71f458eba)

