`````````````````**Java Atomic**`````````````````

In Java, atomic variables and operations used in concurrency. The multi-threading environment leads to a problem when concurrency is unified. The shared entity such as objects and variables may be changed during the execution of the program. Hence, they may lead to inconsistency of the program. So, it is important to take care of the shared entity while accessing concurrently. In such cases, the atomic variable can be a solution to it. In this section, we will discuss atomic classes, atomic variables, atomic operations, along with examples.

Atomic Operations
Those operations that always execute together is known as the atomic operations or atomic action. All the atomic operations either execute effectively happens all at once or it does not happen at all.

Atomic classes examples:

Atomic boolean
Atomic integer
Atomic long
Atomic integer array
Atomic long array

<img width="220" alt="image" src="https://user-images.githubusercontent.com/43350173/182040173-3053200f-8697-457c-953f-19fddc315bf1.png">
