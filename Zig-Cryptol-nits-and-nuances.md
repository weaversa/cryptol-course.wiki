* Is there a :help mechanism for language idioms such as '`', '\\', '<|' ...?

* The <| ... |> polynomial representation appears to require the use of x in the representation
```
Cryptol> <| x^^2 + 1 |>
0x5
Cryptol> <| y^^2 + 1 |>
Parse error at <interactive>:1:4,
  unexpected: y
Cryptol> 
```

* `0x1 == 1` and `0b1 == 1` but `0x1 != 0b1`

