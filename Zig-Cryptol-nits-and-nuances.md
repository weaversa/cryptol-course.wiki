# Language nits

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

# Cryptol training aspects

As the course plays out, it seems that it's striving to be a soup to nuts presentation of Cryptol.  The implicit (explicit?) end-goal is for the student to progress from "How do you spell Cryptol?" to "Gimme that spec, I can whip out a Cryptol rendering of it peppered with useful properties."  There may be value in considering a variety of audiences/goals and an interwoven (though not necessarily sequential) set of educational materials, somewhat along the lines of the O'Reilly books of "Learning <X>" || "Programming in <X>" || "Thinking in <X>" || "<X> Cookbook".   