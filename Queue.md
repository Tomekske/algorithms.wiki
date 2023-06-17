![Queue](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20221213113312/Queue-Data-Structures.png)



# Usage

# Operations
**Main operations**
- **Push:** Adds an element to the top of the stack
- **Pop:** Removes the top element from the stack

**Additional operations**
- **Peek:** Access the top element of the stack without removing it
- **Size:** Returns the number of elements in the stack
- **Clear:** Removes all elements from the stack

## Push Operation
### Pseudo Code
```
class
    private stack: array
    
    procedure push(item)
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
    
    procedure pop()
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