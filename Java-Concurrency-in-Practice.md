## Thread Safety
* an object’s state is its data, stored in state variables such as instance or static fields.
* An object’s state may include fields from other, dependent objects; a HashMap’s state is partially stored in the HashMap object itself, but also in many Map.Entry objects.
* An object’s state encompasses any data that can affect its externally visible behavior

**By shared, we mean that a variable could be accessed by multiple threads; by mutable, we mean that its value could change during its lifetime.**

**Whenever more than one thread accesses a given state variable, and one of them might write to it, they all must coordinate their access to it using synchronization.**

### Important
If multiple threads access the same mutable state variable without appropriate synchronization, your program is broken. There are three ways to fix it:
* Don’t share the state variable across threads;
* Make the state variable immutable; or
* Use synchronization whenever accessing the state variable.

**It is far easier to design a class to be thread-safe than to retrofit it for thread safety later**