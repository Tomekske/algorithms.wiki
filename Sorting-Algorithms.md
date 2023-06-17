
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
The insertion sort algorithm is a simple sorting algorithm that builds the final sorted list one item at a time. It works by iterating through the input list and repeatedly inserting each element into its correct position in the already sorted portion of the list.

Here's how the insertion sort algorithm works:

1. Start with the second element (index 1) of the list and consider it as the "key"
1. Compare the key with the element(s) before it in the sorted portion of the list. Move the greater elements one position up to make space for inserting the key
1. Repeat step 2 until either the key is in its correct position or there are no more elements left in the sorted portion
1. Move to the next element (increment the key position by 1) and repeat steps 2 and 3 until all elements have been processed.
1. The result is a sorted list in ascending order

The insertion sort algorithm has a time complexity of $O(n^2)$ in the worst and average cases, where n is the number of elements in the list. It performs well on small lists and is efficient for partially sorted or nearly sorted lists. It is also an in-place sorting algorithm, requiring only a constant amount of additional space.
### Pseudo Code
```
procedure insertionSort(A: list)
    n = length(A)
    for i from 1 to n-1 do
        key = A[i]
        j = i - 1
        
        while j >= 0 and A[j] > key do
            A[j + 1] = A[j]
            j = j - 1
        end while
        
        A[j + 1] = key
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
- Simplicity: Insertion sort is relatively simple to understand and implement. It has a straightforward logic compared to more complex sorting algorithms
- Efficient for Small Lists or Partially Sorted Lists: Insertion sort performs well for small lists or partially sorted lists. It has a best-case time complexity of O(n) when the input is already sorted, making it efficient in such scenarios
- In-Place Sorting: Insertion sort operates in-place, meaning it does not require additional memory beyond the original list. It is memory efficient and suitable for scenarios with limited memory resources
- Adaptive: Insertion sort is adaptive and efficient in scenarios where the input list is already partially sorted. It requires fewer comparisons and swaps to sort the list in such cases, leading to improved performance

**Cons**
- **Inefficiency for Large Lists:** Insertion sort has a time complexity of O(n^2) in the average and worst cases. This makes it inefficient for sorting large lists, as the number of comparisons and shifts grows quadratically with the input size
- **Lack of Efficiency for Randomly Sorted Lists:** When the input list is randomly ordered or in reverse order, insertion sort's performance degrades. It requires more comparisons and shifts to sort the list, resulting in decreased efficiency
- **Not Suitable for Large-Scale Applications:** Due to its relatively high time complexity, insertion sort is not commonly used in large-scale applications or scenarios where performance is a critical factor. More efficient sorting algorithms like merge sort or quicksort are preferred in such cases
- **Unstable Sorting:** It does not guarantee the preservation of the relative order of equal elements during the sorting process

# Merge Sort

# Quick Sort

# Heapsort


