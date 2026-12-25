| **Container**             | **Header**        | **Type**              | **Utilization / When to Use**                                                         |
| ------------------------- | ----------------- | --------------------- | ------------------------------------------------------------------------------------- |
| `std::array`              | `<array>`         | Sequence              | Fixed-size array known at compile time; safer and more expressive than C-style arrays |
| `std::vector`             | `<vector>`        | Sequence              | Dynamic array; fast random access; most commonly used container                       |
| `std::deque`              | `<deque>`         | Sequence              | Fast insertion/removal at both front and back                                         |
| `std::list`               | `<list>`          | Sequence              | Doubly linked list; frequent insertions/removals in the middle                        |
| `std::forward_list`       | `<forward_list>`  | Sequence              | Singly linked list; minimal memory overhead                                           |
| `std::set`                | `<set>`           | Associative           | Sorted unique elements; fast lookup (log n)                                           |
| `std::multiset`           | `<set>`           | Associative           | Sorted elements with duplicates allowed                                               |
| `std::map`                | `<map>`           | Associative           | Key–value pairs; sorted by key; fast lookup                                           |
| `std::multimap`           | `<map>`           | Associative           | Key–value pairs; sorted; duplicate keys allowed                                       |
| `std::unordered_set`      | `<unordered_set>` | Unordered Associative | Unique elements; very fast average lookup (hash table)                                |
| `std::unordered_multiset` | `<unordered_set>` | Unordered Associative | Allows duplicate elements; hash-based                                                 |
| `std::unordered_map`      | `<unordered_map>` | Unordered Associative | Key–value pairs; very fast average lookup                                             |
| `std::unordered_multimap` | `<unordered_map>` | Unordered Associative | Key–value pairs; duplicate keys allowed                                               |
| `std::stack`              | `<stack>`         | Container Adapter     | LIFO operations (push/pop only)                                                       |
| `std::queue`              | `<queue>`         | Container Adapter     | FIFO operations                                                                       |
| `std::priority_queue`     | `<queue>`         | Container Adapter     | Always retrieves highest-priority element                                             |
| `std::span` (C++20)       | `<span>`          | View                  | Non-owning view over a contiguous sequence                                            |
| `std::string`             | `<string>`        | Specialized           | Text manipulation and storage                                                         |

## map

https://www.geeksforgeeks.org/cpp/map-associative-containers-the-c-standard-template-library-stl/

A map is a container that stores a key with its value

```
std::map<TypeKey, TypeValue> map; // creating a map

// add a value to a key
map[key] = value;

// add a value and a key
map.insert({key, value});

// access
map[key]
map.at(key)

// research
map.find(key)

// erase
map.erase(key);
```

## stack

Stacks are a type of container adaptor, specifically designed to operate in a LIFO context (last-in first-out), where elements are inserted and extracted only from one end of the container.

Elements are _pushed_/_popped_ from the _"back"_ of the specific container, which is known as the _top_ of the stack.

```
// header
#include <stack>

// declaration
stack<Type> nom_de_la_pile;

// add items
maPile.push(items);

// go to the top : Returns a reference to the most recent item.
cout << maPile.top();

// Remove top (pop) : Removes the element at the top (there is no value return)
maPile.pop();

// Check if empty
if (!maPile.empty()) {
    cout << maPile.top();
}

// size 
cout << maPile.size();
```

## Common methods

| **Function**            | **Used With**                                  | **Utilization / What It Does**                       |
| ----------------------- | ---------------------------------------------- | ---------------------------------------------------- |
| `.find(key)`            | `map`, `set`, `unordered_map`, `unordered_set` | Find element by key; returns iterator or `end()`     |
| `.at(key)`              | `map`, `unordered_map`, `vector`, `array`      | Access element with bounds checking                  |
| `.operator[]`           | `map`, `unordered_map`, `vector`, `array`      | Access or insert element (maps insert default value) |
| `.insert(value)`        | Most containers                                | Insert element into container                        |
| `.emplace(args…)`       | Most containers                                | Construct element in-place (more efficient)          |
| `.erase(pos / key)`     | Most containers                                | Remove element(s)                                    |
| `.clear()`              | All containers                                 | Remove all elements                                  |
| `.size()`               | All containers                                 | Get number of elements                               |
| `.empty()`              | All containers                                 | Check if container is empty                          |
| `.begin()`              | All containers                                 | Iterator to first element                            |
| `.end()`                | All containers                                 | Iterator past last element                           |
| `.cbegin()` / `.cend()` | All containers                                 | Const iterators                                      |
| `.push_back(value)`     | `vector`, `deque`, `list`                      | Insert at end                                        |
| `.pop_back()`           | `vector`, `deque`, `list`                      | Remove last element                                  |
| `.push_front(value)`    | `deque`, `list`, `forward_list`                | Insert at front                                      |
| `.pop_front()`          | `deque`, `list`, `forward_list`                | Remove first element                                 |
| `.front()`              | Sequence containers                            | Access first element                                 |
| `.back()`               | Sequence containers                            | Access last element                                  |
| `.data()`               | `vector`, `array`, `string`                    | Get raw pointer to data                              |
| `.reserve(n)`           | `vector`, `string`                             | Pre-allocate memory                                  |
| `.resize(n)`            | `vector`, `deque`, `string`                    | Change container size                                |
| `.capacity()`           | `vector`, `string`                             | Get allocated capacity                               |
| `.count(key)`           | `set`, `map`, unordered versions               | Check existence / count duplicates                   |
| `.lower_bound(key)`     | `map`, `set`                                   | First element ≥ key                                  |
| `.upper_bound(key)`     | `map`, `set`                                   | First element > key                                  |
| `.equal_range(key)`     | `map`, `set`                                   | Get range of equivalent keys                         |
| `.bucket_count()`       | `unordered_*`                                  | Number of hash buckets                               |
| `.load_factor()`        | `unordered_*`                                  | Hash table load factor                               |
| `.rehash(n)`            | `unordered_*`                                  | Rebuild hash table                                   |
