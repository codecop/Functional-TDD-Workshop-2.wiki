Question: How is evolutionary TDD working in FP
* Intro: [Evolutionary Design slides by Adi](https://de.slideshare.net/adibolb/evolutionary-design-inductive-and-deductive-paris-nooct-2017)
* [Mars Rover Kata](http://www.jspcore.com/mars-rover-kata/)
* working in (Gambit) Scheme on Peter's machine
* [Scheme function reference](http://sicp.ai.mit.edu/Fall-2004/manuals/scheme-7.5.5/doc/scheme_7.html)
* [our Solution](https://bitbucket.org/pkofler/fp-emergent-design), tag `after-session-1`
* Frege solution: https://github.com/Dierk/fregeTutorial/blob/492366f6e2a9722b7325780b86f60973a24be351/src/main/frege/MarsRover.fr 
 and test:
https://github.com/Dierk/fregeTutorial/blob/492366f6e2a9722b7325780b86f60973a24be351/src/test/frege/MarsRoverTest.fr#L19

Notes during coding (taken from code)
* emerging data structure and its accessors = classic product type
* Discussion: if I know I will need something for the API - I can add it now, so I do not have to break code later?
* We started with the outside and now it would not be the outside any more. unclear.
* Some tests are concrete instances of wider properties
* We added a "higher order" test, now I test a composition.
* Johannes wants to bring in all domain terms early, so we have less restructuring later.
* Dierk likes to have little code working because if it is tested we can change it easily.
* I can always add more arguments and use currying

Retro
* Refactoring to add parameters: expanding list to the left and wrapping it
* Functional way is very fine grained.
* approach looks the same like in OO: inductive, focused on naming, adding one after the other
