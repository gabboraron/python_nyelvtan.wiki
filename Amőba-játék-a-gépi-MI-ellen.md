A [tictactoe.py](https://github.com/gabboraron/python_nyelvtan/blob/master/tictactoe/tictactoe.py) egy amőba játék a számítógép elle na mestérseg intelligenciát imitálva.

> 
>  X | X | O
> 
> ---+---+---
>
>  O | X | X
>
> ---+---+---
>
>  X | O | O
>

Az `AI` imitációja:
````Python

def computerMove():
    possibleMoves = [x for x , letter in enumerate(board) if letter == ' ' and x != 0 ]

    for let in ['O', 'X']:
        for idx in possibleMoves:
            boardcp = board[:]
            boardcp[idx] = let
            if whoIsWinner(boardcp) != False:
                return idx

    openCorners = []
    for idx in possibleMoves:
        if idx in [1,3,7,9]:
            openCorners.append(idx)
    if len(openCorners) > 0:
        return selectRandom(openCorners)

    if 5 in possibleMoves:
        return 5
    edgesOpen = []
    for idx in possibleMoves:
        if idx in [2,4,6,8]:
            edgesOpen.append(idx)
    if len(edgesOpen) > 0 :
        return selectRandom(edgesOpen)

````