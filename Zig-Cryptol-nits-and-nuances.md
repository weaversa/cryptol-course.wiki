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
    * (`:t 0x1` is `[4]`; `:t 0b1` is `[1]`; `zext 0b1 == 0x1`)

* Parsing of the `=>` ("produces" is what I'll call it) operator in type signatures:
    * func : {var} (/\*constraints\*/) => in -> in -> in -> out  // fully specified complex type signature
    * func : {var} in -> in -> in -> out // var name and interface specified, no constraints, no "produces" : accepted (seems sloppy)
    * func : {var} => in -> in -> in -> out // var name and interface specified, no constraints, "produces" : error (really?!?)

* Functions that are defined without a type signature seem to be "accepted".  If a type signature is specified, it gets picky about specifying constraints.

* `:set` vs. `:s` - `:set` will tab-complete parameters, but `:s` doesn't

* Weird option value parsing:
```
labs::Language::Basics> :set warnDefaulting
warnDefaulting = off
labs::Language::Basics> :set warnDefaulting=onandanyothercharacterslike23234erg
labs::Language::Basics> :set warnDefaulting
warnDefaulting = on
```

* "Casting"/"propagation" of value types in a sequence:

```
Cryptol> let m = [1,3..11]
Cryptol> m
Showing a specific instance of polymorphic result:
  * Using 'Integer' for type argument 'a' of 'Cryptol::fromThenTo'
[1, 3, 5, 7, 9, 11]
Cryptol> m # [0b11]

[error] at <interactive>:1:1--1:11:
  Unsolvable constraint: 2 >= 4    // *** seriously, that's the best error message you can generate?
Cryptol> m # [0b1111]
[0b0001, 0b0011, 0b0101, 0b0111, 0b1001, 0b1011, 0b1111]
Cryptol> :t it
it : [7][4]
Cryptol> :t m
m : {a} (Literal 11 a) => [6]a
```



# Cryptol training aspects

As the course plays out, it seems that it's striving to be a soup to nuts presentation of Cryptol.  The implicit (explicit?) end-goal is for the student to progress from "How do you spell Cryptol?" to "Gimme that spec, I can whip out a Cryptol rendering of it peppered with useful properties."  There may be value in considering a variety of audiences/goals and an interwoven (though not necessarily sequential) set of educational materials, somewhat along the lines of the O'Reilly books of "Learning XXX" || "Programming in XXX" || "Thinking in XXX" || "XXX Cookbook".   

