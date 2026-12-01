# Question list

| ID | Question | Topic | Favorite | Status | Recall |
| --- | --- | --- | --- | --- | --- |
| [QL-001](answers/QL-001.md) | What are the basics of Python classes, and how do I fix my class code? | OOP Fundamentals | Yes | Answer recorded | Class blueprint; object instance; __init__ initializes attributes; self is current instance. |
| [QL-002](answers/QL-002.md) | What are magic methods, particularly `__repr__()`? | Magic Methods | Yes | Answer recorded | Dunder methods define special behavior; repr developer-facing; str user-facing; !r invokes repr. |
| [QL-003](answers/QL-003.md) | What is the difference between `super().__init__()` and `ParentClass.__init__()`? | Inheritance | Yes | Answer recorded | super follows MRO and binds self; direct parent call requires self; prefer cooperative inheritance. |
| [QL-004](answers/QL-004.md) | Can we define private properties in a module instead of a class? | Encapsulation | Yes | Answer recorded | _name is internal convention; __name is mangled in classes, not modules; __all__ controls wildcard imports. |
| [QL-005](answers/QL-005.md) | When should we use inheritance versus an inner class? | Class Design | Yes | Answer recorded | Inheritance IS-A; composition HAS-A; nested class logical containment. |
| [QL-006](answers/QL-006.md) | How does the `main()` function work in Python? | Entry Point | Yes | Answer recorded | main is a convention; __name__ identifies module; guard prevents execution on import. |
| [QL-007](answers/QL-007.md) | What is an abstract class? Explain with an example. | Abstraction | Yes | Answer recorded | ABC and abstractmethod enforce implementation before instantiation; constructors and concrete methods supported; polymorphism. |
| [QL-008](answers/QL-008.md) | What is composition and why is it needed? | Composition / Class Design | No | Answer recorded | Composition combines objects (HAS-A); delegation, interchangeable dependencies, testability; injection supplies dependencies externally; use inheritance for IS-A. |
