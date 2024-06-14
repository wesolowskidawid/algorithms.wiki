Kopce dwumianowe są strukturą danych, która składa się z drzew dwumianowych. Złożoność obliczeniowa operacji w kopcu dwumianowym zależy od rodzaju operacji:

1. **Dodawanie elementu**:
   - Dodanie elementu do kopca dwumianowego o rozmiarze \( n \) wymaga czasu \( O(\log n) \). Jest to spowodowane koniecznością przeglądania i łączenia drzew dwumianowych w kopcu.

2. **Usuwanie elementu (zdejmowanie minimum)**:
   - Usunięcie minimalnego elementu z kopca dwumianowego o rozmiarze \( n \) również wymaga czasu \( O(\log n) \). Operacja ta wymaga wykonania kilku operacji łączenia drzew dwumianowych w celu zachowania struktury kopca.

3. **Union (łączenie dwóch kopców dwumianowych)**:
   - Łączenie dwóch kopców dwumianowych o rozmiarach \( n \) i \( m \) zajmuje czas \( O(\log(n + m)) \). Proces polega na scalaniu kopców podobnych do scalania liczb binarnych, gdzie porównywane są drzewa dwumianowe o odpowiednich stopniach.

Złożoność operacji dodawania, usuwania elementu oraz łączenia (union) w kopcu dwumianowym wynika z charakterystyki struktury drzew dwumianowych oraz konieczności utrzymania właściwości kopca (np. zachowanie porządku minimalnego dla kopca minimalnego).

## Dodawanie elementu:
![insertdwumian](https://github.com/wesolowskidawid/algorithms/assets/144620020/321f335a-f69b-4e9c-aede-42db6aba353f)

## Usuwanie elementu:
![usuwaniebinomial heap](https://github.com/wesolowskidawid/algorithms/assets/144620020/da04610e-c935-480c-8202-0aa0ac01adb4)
