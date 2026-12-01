---
hide:
  - toc
---
# Question list

<div class="question-list" role="region" aria-label="Interview questions" tabindex="0" markdown="1">

| ID | Question | Topic | Favorite | Status | Recall |
| --- | --- | --- | --- | --- | --- |
| [QL-001](QL-001.md) | What are the basics of Python classes, and how do I fix my class code? | OOP Fundamentals | Yes | Answer recorded | <ul><li>A class is a blueprint. An object is an instance.</li><li>`__init__` initializes attributes.</li><li>`self` refers to the current instance.</li></ul> |
| [QL-002](QL-002.md) | What are magic methods, particularly `__repr__()`? | Magic Methods | Yes | Answer recorded | <ul><li>Dunder methods define special behavior.</li><li>`repr` is for developers. `str` is for users.</li><li>`!r` calls `repr`.</li></ul> |
| [QL-003](QL-003.md) | What is the difference between `super().__init__()` and `ParentClass.__init__()`? | Inheritance | Yes | Answer recorded | <ul><li>`super()` follows the method resolution order (MRO) and binds `self`.</li><li>A direct call to the parent requires `self`.</li><li>Prefer `super()` for cooperative inheritance.</li></ul> |
| [QL-004](QL-004.md) | Can we define private properties in a module instead of a class? | Encapsulation | Yes | Answer recorded | <ul><li>`_name` signals internal use by convention.</li><li>Python mangles `__name` in classes only.</li><li>`__all__` controls wildcard imports.</li></ul> |
| [QL-005](QL-005.md) | When should we use inheritance versus an inner class? | Class Design | Yes | Answer recorded | <ul><li>Inheritance models an IS-A relationship.</li><li>Composition models a HAS-A relationship.</li><li>A nested class groups a related type inside its enclosing class.</li></ul> |
| [QL-006](QL-006.md) | How does the `main()` function work in Python? | Entry Point | Yes | Answer recorded | <ul><li>`main()` is a convention.</li><li>`__name__` identifies the module.</li><li>Use `if __name__ == "__main__":` to run code only when the file is executed directly.</li></ul> |
| [QL-007](QL-007.md) | What is an abstract class? Explain with an example. | Abstraction | Yes | Answer recorded | <ul><li>`ABC` and `@abstractmethod` require implementations before instantiation.</li><li>Abstract classes can include constructors and concrete methods.</li><li>A shared interface supports polymorphism.</li></ul> |
| [QL-008](QL-008.md) | What is composition and why is it needed? | Composition / Class Design | No | Answer recorded | <ul><li>Compose objects to model a HAS-A relationship and delegate work.</li><li>Interchangeable dependencies make testing easier.</li><li>Dependency injection supplies those dependencies from outside.</li><li>Use inheritance for IS-A relationships.</li></ul> |

</div>
