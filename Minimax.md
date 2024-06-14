# Algorytm Minimax

- **Gracz maksymalizujący**: Wybiera ruch, który maksymalizuje wartość.
- **Gracz minimalizujący**: Wybiera ruch, który minimalizuje wartość.

!!! **Od góry zawsze gracz maksymalizujący**
![minimax](https://github.com/wesolowskidawid/algorithms/assets/123513502/64486821-d6d2-414c-8c54-4510689b0dfe)

Zaczynając od dołu, sprawdzamy maksymalne wartości liści drzewa.

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/f088e704-01f2-49fa-b659-bbc1f71547ef)

Następnie kolej minimalizacji, więc w $S_2$, $S_3$ i $S_4$ wpisujemy najmniejszą wartość z liści drzewa (niższej warstwy).

![image](https://github.com/wesolowskidawid/algorithms/assets/123513502/570e9be5-1f94-4046-9374-abc279b772f8)

Na końcu najwyższy punkt ($S_1$) to maksymalna wartość tych poniżej - kolej gracza maksymalizującego.

**Zaznaczając ścieżkę, wybieramy najlepsze ruchy dla gracza maksymalizującego.**

## Pseudokod
```
function minimax(position, depth, maximizingPlayer)

	if depth == 0 or game over in position
		return static evaluation of position

	if maximizingPlayer
		maxEval = -infinity
		for each child of position
			eval = minimax(child, depth - 1, false)
			maxEval = max(maxEval, eval)
		return maxEval

	else
		minEval = +infinity
		for each child of position
			eval = minimax(child, depth - 1, true)
			minEval = min(minEval, eval)
		return minEval

minimax(currentPosition, 3, true)
```