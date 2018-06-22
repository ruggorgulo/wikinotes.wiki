# Tutorials

* [Golangbot tutorial - very good one](https://golangbot.com/learn-golang-series/)
* [Golang tour](https://tour.golang.org/list)
* [Tutorialspoint -  just version 1.4](https://www.tutorialspoint.com/go/go_environment.htm)
* [FAQ](https://golang.org/doc/faq)
* [IDEs and Plugins for Go](https://github.com/golang/go/wiki/IDEsAndTextEditorPlugins)

# Build binaries

* [Packing multiple binaries in a Golang package](https://ieftimov.com/golang-package-multiple-binaries)
* [How should I structure packages for a multiple-binary application?](https://forum.golangbridge.org/t/how-should-i-structure-packages-for-a-multiple-binary-web-application/665)
* [How do you write a package with multiple binaries in it?](https://stackoverflow.com/questions/37680437/how-do-you-write-a-package-with-multiple-binaries-in-it)
* [dependency management tool](https://github.com/golang/dep) - dep is the official experiment, but _not yet_ the official tool. dep is safe for production use.
* [Gogradle is a Gradle plugin](https://github.com/gogradle/gogradle) which provides support for building golang

# What's new
* [What’s new in Google’s Go language](https://www.infoworld.com/article/3201037/application-development/whats-new-in-googles-go-language.html)


# Criticism
"Any newbie must have a chance to read all the go-is-bad arguments before they go too far. So here it is:"
[List of articles that complain about golang's imperfection](https://github.com/ksimka/go-is-not-good)
   * Go does not support templates (aka “Generics”)
   * No exceptions - error handling like in 70's
   * upper-case/lower-case scoping is bad
   * bad dependency management - no versions
   * Not real OOP: no constructors, no virtual functions, no function overloading, polymorphism is broken, 
   * No immutables
   * No `map` / `reduce` / `filter` functions (or functors)


# Trifles & minuscules

* [Date and time formatting](https://medium.com/@simplyianm/how-go-solves-date-and-time-formatting-8a932117c41c)
* [unit testing](https://testfort.com/articles/golang-testing-essential-guide)
* [Defer, Panic, and Recover](https://blog.golang.org/defer-panic-and-recover)
* [Errors are values](https://blog.golang.org/errors-are-values)
* [List of awesome Go storage projects and libraries](https://github.com/gostor/awesome-go-storage)
* [List of awesome Go frameworks, libraries and software](https://github.com/avelino/awesome-go)


# Programming paradigms and techniques

* [Go, the unwritten parts](https://rakyll.org/) Articles mostly about Go. Conventions, best practices, little known practical tips.
* [Go templates](https://github.com/ncw/gotemplate) - Package based templating system for Go
* [goast](https://github.com/go-goast/goast) is AST based meta-programming utility
* [prego](https://github.com/strickyak/prego) is a preprocessor for golang
* [Jennifer](https://github.com/dave/jennifer) is a code generator for Go

## Object oriented programming in Golang

* [Why Go’s structs are superior to class-based inheritance](https://medium.com/@simplyianm/why-gos-structs-are-superior-to-class-based-inheritance-b661ba897c67)
* [The Go type system for newcomers](https://rakyll.org/typesystem/)
* [Is Go object oriented?](https://flaviocopes.com/golang-is-go-object-oriented/) Yes and no. Although Go has types and methods and allows an object-oriented style of programming, there is no type hierarchy.
* [The Problem with Interfaces, and how Go Fixed it](https://dev.to/deanveloper/the-problem-with-interfaces-and-how-go-fixed-it)
* [The empty struct](https://dave.cheney.net/2014/03/25/the-empty-struct)


## Functional programming in Golang

* [Glow: Map Reduce for Golang](https://blog.gopheracademy.com/advent-2015/glow-map-reduce-for-golang/)

### Closures
Not mandatory, but nice to know this pararadigm / technique in non-oop languages, like e.g. golang.

* [Wikipedia](https://en.wikipedia.org/wiki/Closure_(computer_programming))
* [Closures, finally explained](https://reprog.wordpress.com/2010/02/27/closures-finally-explained/)
* [What is a 'Closure'?](https://stackoverflow.com/questions/36636/what-is-a-closure)
* [Why would a program use a closure?](https://softwareengineering.stackexchange.com/questions/285941/why-would-a-program-use-a-closure/285969)


### Functors and Monads

* Functors in Golang are called "Function Literals"
* Monads
   * [Monads for Go Programmers](https://awalterschulze.github.io/blog/post/monads-for-goprogrammers/)
   * Wikipedia: https://en.wikipedia.org/wiki/Monad_(functional_programming)
   * [Monad, Functional Programming features for Golang - implementation](https://github.com/TeaEntityLab/fpGo)
   * [Error Handling in Go](https://www.innoq.com/en/blog/golang-errors-monads/) describes a proposal, not implementation.
   * Monads in other languages
      * _Very good_: [Functional Programming in Pure Java: Functor and Monad Examples](https://dzone.com/articles/functor-and-monad-examples-in-plain-java)
      * [Monads in Java](https://logicaltypes.blogspot.com/2011/09/monads-in-java.html)
      * [Monad - HaskellWiki](https://wiki.haskell.org/Monad)
      * [What a Monad is not - HaskellWiki](https://wiki.haskell.org/What_a_Monad_is_not)

### Tail recursion
Hurray, golang has support for tail recursion.
This technique is extremely usefull in functional languages and very usefull in all others.

* [Benchmark in golang](https://medium.com/@felipedutratine/iterative-vs-recursive-vs-tail-recursive-in-golang-c196ca5fd489)
* [Wikipedia](https://en.wikipedia.org/wiki/Tail_call)
* [What is tail recursion?](https://stackoverflow.com/questions/33923/what-is-tail-recursion)
* [Tail Recursion in several languages (no golang)](https://www.geeksforgeeks.org/tail-recursion/)
* in something completely different (Haskell, Lisp):
   * https://wiki.haskell.org/Tail_recursion
   * http://scienceblogs.com/goodmath/2006/12/20/tail-recursion-iteration-in-ha-1/
   * http://www.lispworks.com/documentation/lcl50/aug/aug-51.html
   * http://wiki.c2.com/?TailRecursion


