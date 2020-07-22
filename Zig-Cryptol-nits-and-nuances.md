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

* The `=>` ("produces" is what I'll call it) operator in type signatures is inconsistent:
    * func : {var} (/\*constraints\*/) => in -> in -> in -> out  // fully specified complex type signature
    * func : {var} in -> in -> in -> out // var name and interface specified, no constraints, no "produces" : accepted (seems sloppy)
    * func : {var} => in -> in -> in -> out // var name and interface specified, no constraints, "produces" : error (really?!?)

* Functions that are defined without a type signature seem to be "accepted".  If a type signature is specified, it gets picky about specifying constraints.


# Cryptol training aspects

As the course plays out, it seems that it's striving to be a soup to nuts presentation of Cryptol.  The implicit (explicit?) end-goal is for the student to progress from "How do you spell Cryptol?" to "Gimme that spec, I can whip out a Cryptol rendering of it peppered with useful properties."  There may be value in considering a variety of audiences/goals and an interwoven (though not necessarily sequential) set of educational materials, somewhat along the lines of the O'Reilly books of "Learning XXX" || "Programming in XXX" || "Thinking in XXX" || "XXX Cookbook".   

