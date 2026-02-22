# Learning Programming Language Theory

Type systems, semantics, parsing, and compiler design.

## Books

### Foundations
- [Types and Programming Languages](https://www.cis.upenn.edu/~bcpierce/tapl/) - Benjamin Pierce. The standard reference on type systems. Start here.
- [Structure and Interpretation of Computer Programs](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/index.html) - Abelson & Sussman. The classic.
- [Practical Foundations for Programming Languages](https://www.cs.cmu.edu/~rwh/pfpl/) - Robert Harper. More rigorous than TAPL, covers more ground.
- [Programming Language Foundations in Agda](https://plfa.github.io/) - Wadler & Kokke. TAPL but formalized in Agda.

### Compilers and Interpreters
- [Crafting Interpreters](https://craftinginterpreters.com/) - Bob Nystrom. Free online. Best practical intro.
- [Engineering a Compiler](https://www.amazon.com/Engineering-Compiler-Keith-Cooper/dp/012088478X) - Cooper & Torczon. Modern compiler engineering.
- [Compiling with Continuations](https://www.amazon.com/Compiling-Continuations-Andrew-W-Appel/dp/052103311X) - Andrew Appel. CPS-based compilation for ML.
- [Modern Compiler Implementation in ML](https://www.amazon.com/Modern-Compiler-Implementation-Andrew-Appel/dp/0521607647) - Andrew Appel. Tiger language, full compiler pipeline.

### Advanced
- [Advanced Topics in Types and Programming Languages](https://www.cis.upenn.edu/~bcpierce/attapl/) - Pierce (editor). Substructural types, dependent types, effect systems.
- [The Implementation of Functional Programming Languages](https://www.microsoft.com/en-us/research/publication/the-implementation-of-functional-programming-languages/) - Simon Peyton Jones. Free online.
- [Purely Functional Data Structures](https://www.amazon.com/Purely-Functional-Data-Structures-Okasaki/dp/0521663504) - Chris Okasaki. Persistent queues, heaps, and trees with efficient amortized bounds using lazy evaluation.

## Papers

### Type Systems
- [Principal Type-Schemes for Functional Programs](https://web.cs.wpi.edu/~cs4536/c12/milner-damas.pdf) - Damas & Milner (1982). Hindley-Milner type inference.
- [A Theory of Type Polymorphism in Programming](https://homepages.inf.ed.ac.uk/wadler/papers/papers-we-love/milner-theory-of-type-polymorphism.pdf) - Milner (1978).
- [Propositions as Types](https://homepages.inf.ed.ac.uk/wadler/papers/propositions-as-types/propositions-as-types.pdf) - Wadler (2015). Curry-Howard for everyone.
- [Substructural Type Systems](https://www.cs.cmu.edu/~fp/courses/15816-s12/misc/walker03.pdf) - David Walker. Linear and affine types.

### Compilation
- [An Incremental Approach to Compiler Construction](http://scheme2006.cs.uchicago.edu/11-ghuloum.pdf) - Ghuloum (2006). Build a compiler incrementally.
- [A Unified Theory of Garbage Collection](https://www.cs.cornell.edu/courses/cs6120/2019fa/blog/unified-theory-gc/) - Bacon, Cheng & Rajan (2004).
- [Partial Evaluation and Automatic Program Generation](https://www.itu.dk/~sestoft/pebook/) - Jones, Gomard, Sestoft. Free online.

### Semantics and Effects
- [Algebraic Effects for the Rest of Us](https://overreacted.io/algebraic-effects-for-the-rest-of-us/) - Dan Abramov. Gentle intro.
- [Notions of Computation and Monads](https://person.dibris.unige.it/moggi-eugenio/ftp/ic91.pdf) - Moggi (1991). Monads as computational effects.
- [The Essence of Functional Programming](https://page.mi.fu-berlin.de/scravy/realworldhaskell/materialien/the-essence-of-functional-programming.pdf) - Wadler (1992).

### Region and Memory
- [Region-Based Memory Management](https://www.irisa.fr/pep/music/people/music-people-talpin/region.pdf) - Tofte & Talpin (1997). Influenced Rust's ownership model.

## Courses

- [UPenn CIS 341: Compilers](https://www.cis.upenn.edu/~cis3410/current/) - Steve Zdancewic.
- [Brown CS 173: Programming Languages](https://cs.brown.edu/courses/csci1730/) - Shriram Krishnamurthi.
- [Cambridge Part II: Types](https://www.cl.cam.ac.uk/teaching/2324/Types/) - Neel Krishnaswami.
- [Cornell CS 6120: Advanced Compilers](https://www.cs.cornell.edu/courses/cs6120/) - Adrian Sampson. With great blog posts.
- [Oregon PL Summer School](https://www.cs.uoregon.edu/research/summerschool/) - Yearly lectures, videos available. World experts on type theory, category theory, and PL semantics.
- [Philip Wadler: Propositions as Types (Strange Loop)](https://www.youtube.com/watch?v=IOiZatlZtGU) - Masterful talk on the Curry-Howard correspondence connecting logic, type theory, and computation.

## Practical

- [Make a Language](https://arzg.github.io/lang/) - Building a language in Rust with chumsky.
- [Write You a Haskell](http://dev.stephendiehl.com/fun/) - Stephen Diehl. Building a Haskell-like language.
- [mal - Make a Lisp](https://github.com/kanaka/mal) - Implement a Lisp in your language of choice.
