## Thread Safety
* an object’s state is its data, stored in state variables such as instance or static fields.
* An object’s state may include fields from other, dependent objects; a HashMap’s state is partially stored in the HashMap object itself, but also in many Map.Entry objects.
* An object’s state encompasses any data that can affect its externally visible behavior

**By shared, we mean that a variable could be accessed by multiple threads; by mutable, we mean that its value could change during its lifetime.**