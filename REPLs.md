In [v0.1.0.0-rc.6](https://github.com/herrmanno/autotool-solver/releases/tag/v0.1.0.0-rc.6) there were three basic REPLs added.

[![asciicast](https://asciinema.org/a/mYkmmY5u0xsnmsLkVsnmlLtOA.png)](https://asciinema.org/a/mYkmmY5u0xsnmsLkVsnmlLtOA)

They work as following:

```
autotool-helper repl sets (or) autotool-helper repl multisets (or) autotool-helper repl rels
```

At the beginning of the REPL a short description of available commands is printed:

```
HELP
  Define new sets relations:     S = {(1,2), (3,4)}
  Define universe:               universe [1,2,3,4]
  Evaluate Expressions like:     (S + R) . (S - R)

  Available operators:
  - &
  - +
  - -
  - .
  - inverse (needs defined universe)
  - transitive_cl
  - reflexive_cl
```

In all three REPLs you can define new entities (`S = {…}`) and evaluate expressions on those (`S + R`).
Note that in the 'rels' (relations) REPL you can also define the relations universe (`universe [1,2,3,4]`), which is needed, if you want to calculate a relation's reflexive closure.

**Important**:
The operator precedence is shown in the REPLs help message. Note that this ordering may differ from the one used in the autotool. If you combine multiple operators of same arity in your evaluation you should always youse parenthesis around each 2-arity operator and its operands.