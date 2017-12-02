Work in progress
----------------

This wiki contains markdown versions of literate Haskell notes from reading Bartosz Milewski's book 
[Category Theory for Programmers](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/).

This is my second reading of the book. To get more out of it, I decided to dedicate some 
time to finding (or coming up with) more code examples.  
This project makes my notes and code examples public.  
Category theory is a very abstract subject. I hope my notes and code will help
others struggling with CT. Internalizing this book will make all of us better programmers. 

### Common conventions used in my notes
- `:` is added to type level operators, for example `:.` is type level composition
- code blocks without language annotations are used for proofs (like equational reasoning) or for code fragments used for documentation/reference only (like typeclass definitions imported from other packages).
- I use the term 'dependently typed' loosely to mean `DataKinds` and friends. 
- I use literate Haskell Bird Style and all Haskell code is converted to code block with Haskell language
annotation

### TOC
#### Notes about Part 1 of the Book.  
Ready for viewing (with some TODOs): 
- [Chapter 3a. Non-Hask categories - example 'dependently typed' categories based on `Nat`](N_P1Ch03a_NatsCat)
- [Chapter 3b. Non-Hask categories - simple 'dependently typed' directed graph categories in Haskell](N_P1Ch03b_FiniteCats)
- [Chapter 7a. Functors - notes on Functor Composition](N_P1Ch07_Functors_Composition)
- [Chapter 7b. Functors that are not endofunctors on Hask in Haskell](N_P1Ch07b_Functors_AcrossCats)
- [Chapter 10. Natural Transformations](N_P1Ch10_NaturalTransformations)

Almost ready for viewing:  
(more soon)

Work-in-progress (reader stay away):   
- [N_P1Ch03c_DiscreteCats](N_P1Ch03c_DiscreteCats)

#### Notes about Part 2.  
Ready for viewing (with some TODOs): 
- [Chapter 2a. Limits and Colimits - `category-extras` Limit and Colimit in the context of the book](N_P2Ch02a_LimitsColimitsExtras)
- [Chapter 2b. Continuity - some not continuous functors and 'dependently typed' proofs in Haskell](N_P2Ch02b_Continuity)
- [Chapter 2c. Equalizer - see how far I can go trying to define equalizer in Haskell](N_P1Ch03c_Equalizer)
- [Chapter 3. Free Monad and foldMap, my eureka moment](N_P2Ch03_FreeMonoidFoldMap)
- [Chapter 5. N_P2Ch05a_YonedaAndMap - Yoneda Lemma as stronger, freer, and faster `fmap`](N_P2Ch05a_YonedaAndMap)

Almost ready for viewing:  
(more soon)

Work-in-progress (reader stay away):   
- [N_P2Ch05b_YonedaNonHask - Investigation of Yoneda from non-Hask categories](N_P2Ch05b_YonedaNonHask)
