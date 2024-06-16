### B-Drzewa

Link: [B-Drzewa](https://github.com/wesolowskidawid/algorithms/blob/main/b-tree.py)

## Dla B-drzewa o parametrach T=4 i h=4, gdzie:

- \( T \) (tzw. stopień drzewa) jest równy 4,
- \( h \) (wysokość drzewa) jest również równy 4.

1. **Maksymalna liczba kluczy** w węźle:
   - Maksymalna liczba kluczy w węźle B-drzewa jest równa:
   $K_{max}=(2T)^{h+1}-1$
   - Maksymalna liczba kluczy w węźle B-drzewa wynosi 32767.

2. **Minimalna liczba kluczy** w węźle:
   - Minimalna liczba kluczy w węźle B-drzewa wynosi:
   $K_{min}=2T^h-1$
   - Minimalna liczba kluczy w węźle B-drzewa wynosi 511.

3. **Maksymalna liczba węzłów**:
   - Maksymalna liczba węzłów B-drzewa wynosi:
   $N_{max}=\Large\frac{1-(2T)^{h+1}}{1-2T}$
   - Maksymalna liczba węzłów B-drzewa wynosi 4681.

4. **Minimalna liczba węzłów**:
   - Minimalna liczba węzłów B-drzewa wynosi:
   $N_{min}=1+2(\Large\frac{1-T^h}{1-T})$
   - Minimalna liczba węzłów B-drzewa wynosi 1 + 4 + 16 + 64 + 256 = 171.