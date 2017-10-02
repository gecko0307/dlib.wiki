# dlib.container
This package implements generic GC-free data containers, such as linked list, dynamic array, dictionary, etc. They are based on `dlib.core.memory` allocators. `dlib.container` is useful when writing applications with manual memory management.

### Modules
* [[dlib.container.array|dlib.container.array]] - dynamic (expandable) array with random access
* [[dlib.container.bst|dlib.container.bst]] - binary search tree
* [[dlib.container.dict|dlib.container.dict]] - trie-based dictionary (associative array) that can use any type as a key. No hash functions are required
* [[dlib.container.linkedlist|dlib.container.linkedlist]] - singly linked list
* [[dlib.container.queue|dlib.container.queue]] - queue (based on linked list)
* [[dlib.container.stack|dlib.container.stack]] - stack (based on linked list)