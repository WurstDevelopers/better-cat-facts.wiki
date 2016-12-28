## Why Functional Programming Matters ##
* Solves many of the problems of parallel processing 
    * Our computer's clock speeds are no longer increasing
    * But we are getting more processors
    * We need to get parallelism in our programs to take advantage of that
* In my opinion it leads to cleaner and clearer code
* It tends to eliminate many of the failure modes in object oriented programming
    * Implicit nulls are no more in many functional languages
* [Goofy Video on Functional Programming][Goofy Video on Functional Programming]

## Hallmarks of Functional Programming ##
1. Immutability
    * Recursion 
    * Leads to easy parallelization 
2. First Class Functions
    * You can pass functions around easily!
3. Pure Functions - Lacking Side Effects
    * Easy to test
    * Will always result in the same if you pass the same input

## Functional Languages that I'm fond of ##

* [Haskell][Haskell]
    * Best one to learn functional programming because there is no mutable state
* F#
    * Functional Language on .NET. First one I learned. Is "functional first" but has looping concepts.
* Clojure
* Elixir



[Haskell]: https://www.haskell.org/
[Goofy Video on Functional Programming]: https://cleancoders.com/episode/clean-code-episode-0/show?autoplay=true