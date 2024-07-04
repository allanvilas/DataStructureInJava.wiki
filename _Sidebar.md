# LinkedList

A LinkedList in Java is a linear data structure that consists of a sequence of elements, where each element (node) contains a reference (link) to the next element in the sequence. This structure allows for efficient insertion and removal of elements from both ends (head and tail) and provides flexibility in managing collections of data.

```mermaid
---
title: Linked List Example
---

classDiagram
direction RL
LinkedList <|-- linearStructure: implements
Node --o LinkedList : first
Node --o Node : Next
Node --o LinkedList : Last

class linearStructure {
   <<interface>>
   +int size()
   +void clear()
   +boolean isEmpty()
   +void add(T value)
   +boolean insert(T value,int index)
   +Object get(int index)
   +boolean set(T value,int index)
   +Object getFirst()
   +Object getLast()
   +Object remove(int index)
   +Object removeFirst()
   +Object removeLast()
}
class LinkedList {
   -Node~T~ first
   -Node~T~ last
   -int length 
   +void prepend(T data)
}

class Node {
   -T value
   -Node~T~ next
   +T getValue()
} 
```
## Key Characteristics:
Dynamic Size: Unlike arrays, a LinkedList can grow and shrink in size dynamically, making it more flexible for handling varying amounts of data.
Element Insertion/Deletion: Adding or removing elements is efficient, especially at the beginning or the end of the list. However, accessing elements by index can be slower compared to arrays.
Node Structure: Each node in a LinkedList contains two parts: the data and a reference to the next node.
### Common Operations:
Addition: Elements can be added to the front, end, or at a specific position within the list.
Removal: Elements can be removed from the front, end, or a specific position within the list.
Traversal: The list can be traversed to access or modify elements, often involving iterating from the head to the tail.
Searching: Elements can be searched for within the list, although this may require traversing the list sequentially.
### Use Cases:
LinkedList is particularly useful when:

Frequent insertions and deletions are required.
Memory usage needs to be efficient for dynamically sized collections.
You need a flexible data structure to represent sequences of elements where the order may frequently change.

#### Features:
- **size()**: returns the size of the list.
- **get(int index)**: Returns the element at the specified index.
- **getFirst(int index)**: Returns the first element from the list.
- **getLast(int index)**: Returns the last element from the list.
- **set(T value,int index)**: Updates the element at the specified index.
- **add(T data)**: Adds an element to the end of the list.
- **remove(int index)**: Removes the element at the specified index.
- **removeFirst()**: Removes the first element from the list.
- **removeLast()**: Removes the last element from the list.
- **clear()**: Removes all elements from the list.
- **isEmpty()**: Check if the list is empty.
- **insert(T value,int index)**: Inserts an element at the specified index.
- **addFirst(T data)**: Adds an element to the beginning of the list.

#### Future Implementations:
- **contains(T data)**: Checks if an element exists in the list.
- **reverse()**: Reverses the order of elements in the list.
- **indexOf(T data)**: Returns the index of the specified element.
- **size()**: Returns the number of elements in the list.