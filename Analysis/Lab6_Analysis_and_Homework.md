# CENG 201 – LAB 6 Analysis and Homework
**Student:** Sudenaz Çakır  
**Student ID:** 230446030

## Exercise 1 – Browser History Analysis

### 1. Current page after each operation

| Operation | Current page |
|---|---|
| Initial state | No page (null) |
| Visit Google | google.com |
| Visit YouTube | youtube.com |
| Go back | google.com |
| Visit Facebook | Facebook.com |
| Go back | google.com |
| Go forward | Facebook.com |
| Visit StackOverflow | stackoverflow.com |

### 2. What happens to the forward stack when a new page is visited?
The forward stack is cleared. A new visit creates a different navigation path, so pages that were available through the Forward button can no longer be reached through that old path.

### 3. Why are stacks appropriate for this problem?
Browser navigation follows the LIFO (Last In, First Out) rule. The most recently left page is the first page that should be restored by Back, and the most recently left page after going back is the first one restored by Forward. Therefore, two stacks naturally model Back and Forward navigation.

### 4. Time complexity

Let n be the number of elements in the relevant stack.

| Method | Time complexity | Explanation |
|---|---|---|
| push() | O(1) | A new node is linked directly before the current top. |
| pop() | O(1) | The top reference is moved to the next node. |
| peek() | O(1) | The top node is read without changing the stack. |
| visit() | O(n) worst case | Pushing the current page is O(1), but clearing the forward stack may pop all n stored pages. |
| goBack() | O(1) | One push and one pop are performed. |
| goForward() | O(1) | One push and one pop are performed. |

## Exercise 2 – Reverse an Array Using Recursion

### Time complexity
**O(n)** – Each recursive call swaps one pair of elements. Approximately n/2 pairs are processed, and constants are ignored in Big-O notation.

**Auxiliary space complexity:** O(n) in the worst case because recursive calls use the call stack (approximately n/2 calls).

The method modifies the original array in place. It does not create a second array and contains no loop.

---

# HOMEWORK

## A. Operation complexity analysis

Assumptions: all structures are linked-list implementations as described in the assignment. The singly linked list has only a head reference; the doubly linked list has head and tail references; the stack has a top reference; and the queue has front and rear references.

| Operation | Singly Linked List | Doubly Linked List | Stack | Queue |
|---|---:|---:|---:|---:|
| Insert at beginning | O(1) | O(1) | O(1) | O(1)* |
| Insert at end | O(n) | O(1) | O(n)** | O(1) |
| Delete from beginning | O(1) | O(1) | O(1) | O(1) |
| Delete from end | O(n) | O(1) | O(n)** | O(n)** |
| Access the middle element | O(n) | O(n) | O(n) | O(n) |
| Search for a value | O(n) | O(n) | O(n) | O(n) |
| Peek at first/top element | O(1) | O(1) | O(1) | O(1) |

\* For a queue, inserting at the front is a structural linked-list insertion that takes O(1), but it is not the normal enqueue operation and changes the usual FIFO order. Normal queue insertion is at the rear.

\** Stack operations are normally push/pop at the top and queue operations are normally enqueue at the rear/dequeue at the front. The O(n) entries describe performing the non-standard opposite-end insertion/deletion on the underlying singly linked list when only the specified top/front/rear reference is available. For a queue, deleting the rear requires finding its predecessor, so it is O(n).

## B. Scenario analysis

### Scenario 1
**Choice:** Singly linked list.

Inserting at the beginning takes O(1), because the new node can point to the current head and then become the head. Deleting from the beginning also takes O(1), because head is moved to head.next.

### Scenario 2
**Choice:** Doubly linked list with head and tail references.

A doubly linked list supports movement in both directions because each node has both next and previous references. Since the list also keeps a tail reference, deleting the last node takes O(1): tail can move directly to tail.prev.

In a singly linked list with only a head reference, deleting the last node takes O(n), because the list must be traversed to find the node immediately before the last node.

### Scenario 3
**Choice:** Queue implemented using a linked list with front and rear references.

Insertion (enqueue at rear) is O(1), and deletion (dequeue from front) is O(1). A stack is inappropriate because it follows LIFO, so the most recently submitted document would be printed first. A printer must follow FIFO order.

## C. Analyze the sequence

Initial list: 10 → 20 → 30 → 40 → 50 → null. There is no tail pointer.

| Step | Operation | Time complexity | Explanation |
|---|---|---:|---|
| 1 | Insert 5 at the beginning | O(1) | Update the new node and head references. |
| 2 | Insert 60 at the end | O(n) | Traverse from head to the last node because there is no tail pointer. |
| 3 | Delete the node containing 30 | O(n) | Traverse to find the node and its predecessor. |
| 4 | Search for 40 | O(n) | In the worst case, each node may need to be checked. |
| 5 | Delete the last node | O(n) | Traverse to find the node before the last node. |
| 6 | Access the middle element | O(n) | Traverse from the head to the middle position. |

### b. Which operations require traversing the list?
Inserting at the end, deleting the node containing 30, searching for 40, deleting the last node, and accessing the middle element require traversal. Inserting at the beginning does not.

### c. How would deleting the last node change in a doubly linked list with head and tail references?
It becomes O(1). The tail reference identifies the last node, and its previous reference identifies the new last node directly. The new tail's next reference is set to null.

### d. If the list contains 10,000 elements instead of 5, which operations become significantly more expensive?
The traversal-based operations become more expensive as the list grows: insertion at the end, deletion by value, searching, deletion at the end, and accessing the middle element. Their worst-case running time grows linearly, O(n). Insertion at the beginning remains O(1).
