Although Swift is a new language, released in 2014, it reintroduced C/C++ like `struct` data structure. Structs and classes has a lot in common. Based on Apple Inc. “[he Swift Programming Language.](https://itun.es/ca/jEUH0.l)” book, both have following capabilities:

* Define properties to store values
* Define methods to provide functionality
* Define subscripts to provide access to their values using subscript syntax
* Define initializers to set up their initial state
* Be extended to expand their functionality beyond a default implementation
* Conform to protocols to provide standard functionality of a certain kind

Classes though, has the following extra attributes: 

* Inheritance enables one class to inherit the characteristics of another.
* Type casting enables you to check and interpret the type of a class instance at runtime.
* Deinitializers enable an instance of a class to free up any resources it has assigned.
* Reference counting allows more than one reference to a class instance.

Additionally, struct are passed by value in Swift. Taking these facts into account, I decided to use struct to represent all models in TouchGRL for the following reasons: 

* Reduced memory foot print. 
* Reduced memory management overhead
* Increased application automated tests
* Potential of using functional programming paradigm in the application. 

To understand the last two points, please visit the following links: 

* [Making Friends with Value Types](http://realm.io/news/andy-matuschak-controlling-complexity/)
* [BOUNDARIES](https://www.destroyallsoftware.com/talks/boundaries)
* [Are We There Yet?](http://www.infoq.com/presentations/Are-We-There-Yet-Rich-Hickey)
* [ Structure and Interpretation of Computer Programs](http://mitpress.mit.edu/sicp/)
* [Enemy of the State](https://www.youtube.com/watch?v=7AqXBuJOJkY)