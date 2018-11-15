# Four In A Row <br>

## An overview of Main.java
![](https://github.com/mathmerizing/Connect_Four/blob/master/documentation/Main.png) <br>

## An overview of Board.java
![](https://github.com/mathmerizing/Connect_Four/blob/master/documentation/Board.png) <br>

## An overview of Player.java and the children of the Player class
![](https://github.com/mathmerizing/Connect_Four/blob/master/documentation/Player.png) <br>

## An overview of Minimax.java
![](https://github.com/mathmerizing/Connect_Four/blob/master/documentation/Minimax.png) <br>

### Pseudo-code for minimax with alpha-beta pruning:
<pre>function alphabeta(node, depth, α, β, maximizingPlayer) is 
    if depth = 0 or node is a terminal node then 
        return the heuristic value of node
    if maximizingPlayer then 
        value := −∞
        for each child of node do
            value := max(value, alphabeta(child, depth − 1, α, β, FALSE))
            α := max(α, value)
            if α ≥ β then 
                break (* β cut-off *) 
        return value 
    else 
        value := +∞ 
        for each child of node do 
            value := min(value, alphabeta(child, depth − 1, α, β, TRUE))
            β := min(β, value) 
            if α ≥ β then 
                break (* α cut-off *)
        return value </pre>

source: [Wikipedia: Alpha-beta pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning)