Question: Will the emergent design be the same as the front up FP design?
* Balanced Parentheses Kata
* TDD using Haskell (Dierk's machine)
    * Frege test from trying to derive the solution in the TDD way: https://github.com/Dierk/fregeTutorial/blob/492366f6e2a9722b7325780b86f60973a24be351/src/test/frege/BalancedParenthesesTest.fr
    * Implementation of that test: https://github.com/Dierk/fregeTutorial/blob/492366f6e2a9722b7325780b86f60973a24be351/src/main/frege/BalancedParentheses.fr#L11
* balanced parens kata solutions in purescript: https://gist.github.com/Dierk/2cfbb9d42c1d142a3c822ae9c36bd92a
* reference solution from Dierk using monoidal parser (at bottom)

Notes
* "functional" == repeated transformation of data
* monoidal is a building block, we look for that like when you learn a new design pattern.
* naming: use single character name only when used on same line

Conclusion: 
* If you know a certain pattern, it is more likely you test drive the solution following that pattern

Monoidal Frege solution:
```
module Insight where

import Data.Monoid
import Data.Foldable (foldMap)

data Balance = Bal Int Int -- number of ))), number of (((
derive Eq Balance

instance Monoid Balance where
  mempty = Bal 0 0
  mappend (Bal a b) (Bal c d)
    | b <= c = Bal (a + c - b) (d) -- less ( than matching )) so overflow goes to the left
    | true   = Bal (a) (d + b - c) -- otherwise to the right

parse :: Char -> Balance
parse ')' = Bal 1 0
parse '(' = Bal 0 1
parse _   = Bal 0 0

isBalanced :: String -> Bool
isBalanced str = Bal 0 0 == foldr mappend mempty (map parse (unpacked str))
-- isBalanced str = Bal 0 0 == foldr (mappend . parse) mempty (unpacked str)
-- isBalanced str = Bal 0 0 == foldMap parse (unpacked str)

main = do
  println $ false == isBalanced  "("
  println $ false == isBalanced  "))(("
  println $ false == isBalanced  ")"
  println $ true  == isBalanced  "()"
  println $ false == isBalanced  ")()"
  println $ false == isBalanced  "(()"
  println $ false == isBalanced  "())"
  println $ true  == isBalanced  "((()())())()"
```
