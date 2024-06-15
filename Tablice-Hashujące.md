![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/01ff1417-6ba2-41cf-aff5-6f17ac6458bc)

# Hashowanie modularne

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/58fa35aa-aacf-4870-a886-9caa28b19112)

## Kroki:
![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/8baa88d6-3b45-4211-b28a-4917ea95dea0)
1. Dodajemy +10 ze wzoru: $h(10)=10 mod 9=1$
2. Po operacjach +10, +8, +24, +7 oraz +13 trafiamy na +33 ($h(33)=33mod9=6$) co powoduje kolizje z elementem 24 na miejscu 6.
![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/1b322a33-f105-47a2-813e-ba4d78b277da)
3. Aby umieścić element 33, unikamy kolizji wybierając następny wolny element korzystając z `linear probing`: nie mamy miejsca na 7 ani 8 kluczu, zatem korzystamy z klucza $0$.
![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/16c27c91-73b6-4a4a-990e-ae8e3d534323)
4. Podobna sytuacja występuje z +15, które powinno zająć miejsce 6. Unikając kolizji, stawiamy je na miejsce 2.
![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/abe2ef12-7013-43e5-8fd3-d33d5e97f5d4)
5. Usuwając elementy, zaznaczamy je w tablicy jako `DELETED`, co powoduje zmiany w implementacji (które powinny przyspieszyć operacje?):
    - Teoria: `For linear probing, Knuth suggests that a simple approach is to have a way to mark a slot as empty, deleted, or occupied. Mark a removed occupant slot as deleted so that overflow by linear probing will skip past it, but if an insertion is needed, you can fill the first deleted slot that you passed over [The Art of Computer Programming, vol.3: Sorting and Searching, section 6.4 Hashing, p. 533 (ed.2)]. This assumes that deletions are rather rare.`
    - Zmiany w kodzie:

```
# Wyszukiwanie (SEARCH):

if table[j] == None: return None
if table[j] == DELETED: continue
if table[j].key == key: return table[j]

# Wstawianie (INSERTION):

if table[j] == None or table[j] == DELETED:
```

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/4fc59c28-add4-4267-b508-8c55f71be751)
