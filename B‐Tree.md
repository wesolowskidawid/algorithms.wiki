### B-Drzewa

Link: [B-Drzewa](https://github.com/wesolowskidawid/algorithms/blob/main/b-tree.py)

## Dla B-drzewa o parametrach T=4 i h=4, gdzie:

- \( T \) (tzw. stopień drzewa) jest równy 4,
- \( h \) (wysokość drzewa) jest również równy 4.

1. **Maksymalna liczba kluczy** w węźle:
   Maksymalna liczba kluczy w węźle B-drzewa jest równa \( 2T - 1 \). W tym przypadku \( T = 4 \), więc:
   Maksymalna liczba kluczy w węźle B-drzewa wynosi 7.

2. **Minimalna liczba kluczy** w węźle:
   Minimalna liczba kluczy w węźle B-drzewa wynosi \( T - 1 \). Dla \( T = 4 \):
   Minimalna liczba kluczy w węźle B-drzewa wynosi 3.

3. **Maksymalna liczba węzłów**:
   Maksymalna liczba węzłów B-drzewa wynosi \( Σ(i=0...h) z (2T)^i \), bo na każdym poziomie każdy z węzłów może mieć maksymalnie 2T dzieci, a zaczynamy 
   od 1 węzła - roota. Dla \( T = 4 i h = 4 \):
   Maksymalna liczba węzłów B-drzewa wynosi 1 + 8 + 64 + 512 + 4096 = 4681.

4. **Minimalna liczba węzłów**:
   Minimalna liczba węzłów B-drzewa wynosi \( Σ(i=0...h) z (T)^i \). Dla \( T = 4 i h = 4 \):
   Minimalna liczba węzłów B-drzewa wynosi 1 + 4 + 16 + 64 + 256 = 341.