# Arrays

## Definition
A contiguous block of memory storing elements of the same type, accessed via zero-based index.

---

## Complexity

| Operation         | Time       | Notes                        |
|-------------------|------------|------------------------------|
| Access by index   | O(1)       |                              |
| Search (unsorted) | O(n)       | Linear scan                  |
| Search (sorted)   | O(log n)   | Binary search                |
| Insert at end     | O(1) amort | Dynamic array may resize     |
| Insert at i       | O(n)       | Shift elements right         |
| Delete at i       | O(n)       | Shift elements left          |
| Delete at end     | O(1)       |                              |

Space: O(n)

---

## Key Techniques

### Two Pointers
Use two indices moving toward each other or in the same direction.
- Pair sum in sorted array, remove duplicates, container with most water.

```python
left, right = 0, len(arr) - 1
while left < right:
    # process arr[left] and arr[right]
    left += 1
    right -= 1
```

### Sliding Window
Maintain a window [l, r] and expand/shrink it.
- Max subarray of size k, longest substring without repeats.

```python
l = 0
for r in range(len(arr)):
    # add arr[r] to window
    while window_invalid:
        # remove arr[l] from window
        l += 1
    # update answer
```

### Prefix Sum
Precompute cumulative sums for O(1) range queries.

```python
prefix = [0] * (len(arr) + 1)
for i, v in enumerate(arr):
    prefix[i + 1] = prefix[i] + v

# sum of arr[l..r] (inclusive, 0-indexed)
range_sum = prefix[r + 1] - prefix[l]
```

### Kadane's Algorithm — Max Subarray Sum
```python
max_sum = cur = arr[0]
for v in arr[1:]:
    cur = max(v, cur + v)
    max_sum = max(max_sum, cur)
```

### Binary Search on Sorted Array
```python
lo, hi = 0, len(arr) - 1
while lo <= hi:
    mid = (lo + hi) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        lo = mid + 1
    else:
        hi = mid - 1
return -1
```

### Dutch National Flag (3-way partition)
Sort array of 0s, 1s, 2s in O(n) / O(1).
```python
lo = mid = 0
hi = len(arr) - 1
while mid <= hi:
    if arr[mid] == 0:
        arr[lo], arr[mid] = arr[mid], arr[lo]
        lo += 1; mid += 1
    elif arr[mid] == 1:
        mid += 1
    else:
        arr[mid], arr[hi] = arr[hi], arr[mid]
        hi -= 1
```

---

## Classic Problems

| Problem                        | Technique             | Complexity      |
|--------------------------------|-----------------------|-----------------|
| Two Sum                        | Hash map              | O(n)            |
| Best Time to Buy & Sell Stock  | One pass min tracking | O(n)            |
| Maximum Subarray               | Kadane's              | O(n)            |
| Product of Array Except Self   | Prefix + suffix pass  | O(n) / O(1) aux |
| Rotate Array by k              | Reverse trick         | O(n) / O(1)     |
| Find Duplicate (no extra space)| Floyd's cycle         | O(n) / O(1)     |
| Merge Intervals                | Sort + scan           | O(n log n)      |
| Trapping Rain Water            | Two pointers          | O(n) / O(1)     |
| Container With Most Water      | Two pointers          | O(n)            |
| Subarray Sum Equals K          | Prefix sum + hash map | O(n)            |

---

## Common Patterns

- **Moore's Voting** — majority element in O(n) / O(1)
- **Cyclic sort** — place each number at index `num - 1`; useful for find missing/duplicate in range [1..n]
- **In-place reversal** — rotate / palindrome checks without extra space
- **Merge sort divide & conquer** — count inversions, sort linked list

---

## Tips

- Off-by-one: be explicit about inclusive vs. exclusive bounds.
- Overflow: use `lo + (hi - lo) // 2` instead of `(lo + hi) // 2` in languages with fixed int size.
- Empty/single-element arrays are common edge cases — test them first.
- When asked for O(1) space, think two-pointer, in-place reversal, or sign-marking tricks.
- A sorted array unlocks binary search; always check if sorting is allowed.
