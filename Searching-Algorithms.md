# Linear Search
Linear search is a simple search algorithm used to find the presence of a target value within a list or array of elements. It sequentially checks each element of the list until either the target value is found or the end of the list is reached.

## Pseudo Code
```
function linearSearch(list, target):
    for i from 0 to length(list) - 1 do:
        if list[i] equals target then:
            return true
    return false
```

## Complexity
**Time Complexity**
- **Worst case:** $O(n)$
- **Average case:** $O(n)$
- **Best case:** $O(1)$

**Space Complexity** 
- **Worst:** $O(1)$

## Pros and Cons
**Pros**
- **Simplicity:** Linear search is a straightforward algorithm to understand and implement
- **Applicability**: Linear search can be used on any list or array, regardless of whether it is sorted or unsorted. It works on both numeric and non-numeric data.
- **Flexibility:** Linear search can be easily modified to handle various search conditions. For example, it can be adapted to search for multiple occurrences of the target value or to stop after finding the first occurrence.

**Cons**
- **Inefficiency:** Slower search times for large lists
- **Performance on Sorted Lists:** If the list is sorted, linear search is less efficient compared to algorithms designed for sorted data, such as binary search
- **Lack of Early Termination:** Linear search does not terminate early after finding the target value. Even if the target is found early in the list, the algorithm continues searching until the end, resulting in unnecessary iterations
- **Limited Scalability:** Linear search becomes less practical for very large lists or datasets, as the time taken to search through each element increases proportionally

## Usage
- **Small Lists:** Linear search is suitable for small lists or arrays where the number of elements is relatively low.
- **Unsorted Lists:** If the list is unsorted or lacks any specific order, linear search can be a practical choice. Linear search does not rely on any assumptions about the data order, making it applicable in situations where the data is randomly arranged.
- **Simple Implementations:** Linear search is straightforward to implement, making it useful in situations where simplicity is prioritized over search efficiency
- **Partial Matches:** Linear search can be modified to search for partial matches or specific patterns within the elements of a list. It can be helpful when searching for specific substrings or patterns in strings, or for finding elements with specific properties within a collection.
- **Sequential Data Access:** Linear search is effective when the data being searched is stored sequentially in memory or requires sequential access

# Binary Search
## Pseudo Code
## Complexity
## Pros and Cons
## Usage
## Complexity
## Pros and Cons
## Usage

# Binary Search
## Pseudo Code
## Complexity
## Pros and Cons
## Usage