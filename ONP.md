# Odwrócona notacja Polska

Typowy problem stosu - wrzucamy liczby na stos, jeżeli trafimy na operand bierzemy dwie ostatnie wartości na stosie (2x `stack.pop()`) i wykonujemy działanie, wynik wrzucamy spowrotem na stos. Po zakończeniu wejścia wynikiem działania będzie ostatnia wartość na stosie (`stack.pop()`)

## Przykład:
7, 3, 4, 2, -, 1, +, 2, *, +, +

Wrzucamy liczby na stos do czasu napotkania operatora:

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/01ce3d4d-695c-40d2-8268-7c7d6624b9bc)

Wykonujemy operacje dla aktualnego operatora:

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/daf1906e-44d0-4107-ac90-50adfefa55cb)
```
b = stack.pop()
a = stack.pop()
# w tym przypadku operator -> '-'
result = a - b
stack.push(result)
```

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/09bb11fe-6a23-4ac1-a68f-ca3c51fc9de4)

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/195d9545-6ec1-48e4-aa8b-d24acacb2055)

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/4ef1e4e6-7ef1-4530-b4b0-5690dd57742a)

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/aef9bab0-2777-4498-bca6-6e7b33c99a03)


Dający wynik 16
