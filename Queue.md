![Queue](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20221213113312/Queue-Data-Structures.png)

A queue is a data structure that follows the First-In-First-Out (FIFO) principle. It works like a line or queue in real life, where the first person to join is the first to be served. Elements are added to the back and removed from the front, preserving their original order. Queues are commonly used when the order of processing is important, like in task scheduling or job processing.

# Usage
- **Task Scheduling:** Used to manage and schedule tasks or jobs in systems where multiple tasks need to be executed in a specific order. The tasks are added to the queue, and they are processed one by one in the order they were added.
- **Message Queues:** In distributed systems or message-oriented architectures, message queues provide a reliable way to handle asynchronous communication between components. Messages are placed in a queue and processed by different components at their own pace.
- **Breadth-First Search:** Queue data structure is essential in graph algorithms like breadth-first search (BFS), which explores a graph level by level. In BFS, the nodes are visited in the order they were discovered, and a queue is used to manage the nodes that need to be visited.
- **Resource Sharing:** Queues are used to manage shared resources, such as printers, processors, or network connections, where multiple processes or threads need to access the resource in a controlled and ordered manner.
- **Web Servers and Load Balancing:** In web servers and load balancing systems, queues are used to manage incoming requests. The requests are placed in a queue and processed by available resources or servers to balance the load and ensure fair request handling.
- **Event-driven Programming:** In event-driven programming, queues are often used to handle events or callbacks asynchronously. Events are added to a queue and processed in the order they occurred, allowing for efficient event handling and decoupling of components.

# Operations
**Main operations**
- **Enqueue:** Adds an element to the top of the stack
- **Dequeue:** Removes the top element from the stack

**Additional operations**
- **Peek:** Access the top element of the stack without removing it
- **Size:** Returns the number of elements in the stack
- **Clear:** Removes all elements from the stack

## Push Operation
### Pseudo Code
```
class
    private stack: array
    
    procedure enqueue(item)
        if stack is full then
            return null
        else
            stack.add(item)
        end if
    end procedure
end class
```

### Complexity
- **Time:** $O(1)$
- **Space:** $O(1)$

## Pop Operation
### Pseudo Code
```
class
    private stack: array
    
    procedure dequeue()
        if stack is empty then
            return null
        else
            return remove stack[top]
        end if
    end procedure
end class
```

### Complexity
- **Time:** $O(1)$
- **Space:** $O(1)$

## Peek Operation
### Pseudo Code
```
class
    private stack: array
    
    procedure peek()
        if stack is empty then
            return null
        else
            return stack[top]
        end if
    end procedure
end class
```

### Complexity
- **Time:** $O(1)$
- **Space:** $O(1)$

## Size Operation
### Pseudo Code
```
class
    private stack: array
    
    procedure size()
        return stack.length()
    end procedure
end class
```

### Complexity
- **Time:** $O(1)$
- **Space:** $O(1)$

## Clear Operation
### Pseudo Code
```
class
    private stack: array
    
    function clearStack():
        while stack is not empty do:
            pop an element from the stack
        end while
    end function
end class
```

### Complexity
- **Time:** $O(n)$
- **Space:** $O(1)$

# Pros and Cons
**Pros:**
- **LIFO Order:** This allows for easy and efficient access to the most recently added elements. This is particularly useful in scenarios where the order of operations or data is significant
- **Simple Implementation:** Stacks are relatively simple to implement and understand
- **Efficient Push and Pop Operations:** This makes stacks suitable for applications requiring frequent push and pop operations.

**Cons:**
- **Limited Access:** Elements can only be accessed from the top of the stack, and direct access to other elements requires removing all elements above them.
- **Lack of Random Access:** To access elements lower in the stack, all the elements above them must be removed.
- **Size Limitations:** If the stack exceeds its maximum capacity, additional memory allocation or resizing may be required.
- **Lack of Sorting:** To sort elements in a stack, they need to be popped out, stored externally, sorted using other algorithms, and then pushed back onto the stack.