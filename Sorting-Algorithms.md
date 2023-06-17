
In this section, we will explore various sorting algorithms.

# Bubble Sort
The bubble sort algorithm is a simple comparison-based sorting algorithm that repeatedly steps through the list to be sorted, compares adjacent elements, and swaps them if they are in the wrong order. The process is repeated until the list is sorted.

Here's a step-by-step explanation of the bubble sort algorithm:

1. Start with an unsorted list of elements.
1. Compare the first element with the second element. If the first element is greater than the second element, swap them. If not, leave them as they are.
1. Move to the next pair of adjacent elements and compare them in the same way, swapping if necessary. Continue this process until you reach the end of the list.
1. At this point, the largest element will have "bubbled" to the end of the list (i.e., it will be in its correct sorted position).
1. Repeat steps 2-4 for the remaining elements, excluding the last element that has already been sorted.
1. Repeat steps 2-5 until the entire list is sorted. This process will require n-1 passes, where n is the number of elements in the list.
1. Once all the passes are completed, the list will be sorted in ascending order.

The algorithm gets its name from the way larger elements gradually "bubble" to the end of the list during each pass. Bubble sort is known for its simplicity and ease of implementation, but it is not considered efficient for large lists as it has a time complexity of $O(n^2)$, where n is the number of elements in the list.

## Pseudo Code
```
procedure bubbleSort(A: list)
    n = length(A)
    for i from 0 to n-1 do
        for j from 0 to n-i-1 do
            if A[j] > A[j+1] then
                swap A[j] and A[j+1]
            end if
        end for
    end for
end procedure
```

## Complexity
**Time Complexity**
- **Worst case:** $O(n^2)$
- **Average case:** $O(n^2)$
- **Best case:** $O(n)$

**Space Complexity** 
- **Worst:** $O(1)$

## Pros and Cons
**Pros**
- **Simplicity:** Bubble sort is one of the simplest sorting algorithms to understand and implement
- **Space Efficiency:** Bubble sort operates in-place, saving memory resources as it doesn't require additional space apart from a few variables
- **Adaptive:** Bubble sort is adaptive and performs well on partially sorted lists. It can detect if the input is nearly sorted or already sorted, allowing it to terminate early and improve performance in those cases

**Cons**
- **Inefficiency:** Time complexity of $O(n^2)$. This makes it highly inefficient for large lists
- **Lack of Efficiency in Average Case:** Bubble sort's average case performance is also $O(n^2)$. Even when the input is not already sorted or partially sorted
- **Lack of Adaptability:** While bubble sort is adaptive in detecting sorted or partially sorted inputs, it still requires multiple passes through the entire list to ensure proper sorting
- **Stable Sorting:** It achieves stability by performing unnecessary swaps, which adds to its inefficiency

# Insertion Sort

# Merge Sort

# Quick Sort

# Heapsort


