This was created because I wanted the ability to automatically refactor large portions of c/c++ library symbols into something more pleasing to work with.

While I love the performance of `*system-level*` languages, they tend to be quite an inconvenience in readability, either from formatting or naming conventions.
The usual solution is to just fork the library and clean it up use, but this means maintaining a fork that may heavily deviate from the source implementation.

Along with clang format, this helps alleviate the C namespace name hell popular with those libraries or possibly the opposite nested namespace hell c++ libraries may have (if those libraries are even worth using)..

I wanted to try using [zpl](https://github.com/zpl-c) in a somewhat small to mid-sized project.
I plan to also try out the c++ [bx](https://github.com/bkaradzic/bx) library in a future branch and [raylib](https://github.com/raysan5/raylib) for the GUI implementation.

The eventual goal to try to decide what would be my low-level min-spec framework for small projects.

I've been digesting the [*handmade philosophy*](https://handmade.network/manifesto) for some time now (possibly a bit over 2 years) but haven't really been able to try my hand at it.

I want to eventually with that min-spec framework make a minimalist staged metaprogramming layer for c/c++.
It might only support c at the end of the day with it, or become a glorified `#define`replacement, but it will act as a initial design exploration for a language platform project I would like to develop.

