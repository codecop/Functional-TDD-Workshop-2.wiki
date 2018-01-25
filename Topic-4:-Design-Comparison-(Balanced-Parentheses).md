Question: Will the emergent design be the same as the front up FP design?
* Balanced Parentheses Kata
* TDD using Haskell (Dierk's machine)
* reference solution from Dierk using monoidal parser
* Conclusion: If you know a certain pattern, it is more likely you test drive the solution following that pattern

Notes
* "functional" == repeated transformation of data
* monoidal is a building block, we look for that like when you learn a new design pattern.
* naming: use single character name only when used on same line
* balanced parens kata solutions in purescript: https://gist.github.com/Dierk/2cfbb9d42c1d142a3c822ae9c36bd92a
* Frege test from trying to derive the solution in the TDD way: https://github.com/Dierk/fregeTutorial/blob/492366f6e2a9722b7325780b86f60973a24be351/src/test/frege/BalancedParenthesesTest.fr
* Implementation of that test: https://github.com/Dierk/fregeTutorial/blob/492366f6e2a9722b7325780b86f60973a24be351/src/main/frege/BalancedParentheses.fr#L11