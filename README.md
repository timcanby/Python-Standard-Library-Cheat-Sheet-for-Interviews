
# 🐍 Python Standard Library Cheat Sheet for Interviews

*A comprehensive guide to Python's built-in modules and functions for coding interviews*

---

## 📋 Table of Contents

1. [Two Pointers](#two-pointers)
2. [Sliding Window](#sliding-window)
3. [Hashing (Dicts & Sets)](#hashing-dicts--sets)
4. [Stack & Queue](#stack--queue)
5. [Heap / Priority Queue](#heap--priority-queue)
6. [Binary Search](#binary-search)
7. [Dynamic Programming / Memoization](#dynamic-programming--memoization)
8. [Greedy Algorithms](#greedy-algorithms)
9. [Graphs / Trees](#graphs--trees)
10. [Backtracking / Combinatorics](#backtracking--combinatorics)
11. [String Manipulation](#string-manipulation)
12. [Mathematical Operations](#mathematical-operations)
13. [Advanced Iteration](#advanced-iteration)
14. [System & Utilities](#system--utilities)
15. [Time & Space Complexity Reference](#time--space-complexity-reference)

---

## 🎯 Two Pointers

**Technique**: Use two indices moving through a list to find pairs or traverse from both ends.

### Core Built-ins

#### `zip()` - Parallel Iteration
```python
# Combine elements from multiple iterables
for x, y in zip(list1, list2):
    # Process pair (x, y)
    pass

# Example: Check if two strings are anagrams
def are_anagrams(s1, s2):
    return all(c1 == c2 for c1, c2 in zip(sorted(s1), sorted(s2)))
```
**Time Complexity**: O(min(len(iter1), len(iter2)))  
**Space Complexity**: O(1) per iteration

#### `enumerate()` - Index + Value Iteration
```python
# Get both index and value
for i, val in enumerate(nums):
    if condition(val):
        return i

# Example: Two Sum with indices
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
```
**Time Complexity**: O(n)  
**Space Complexity**: O(1) per iteration

### Classic Two Pointers Pattern
```python
# Two Sum in sorted array
def two_sum_sorted(nums, target):
    nums.sort()  # O(n log n)
    left, right = 0, len(nums) - 1
    
    while left < right:
        current_sum = nums[left] + nums[right]
        if current_sum == target:
            return True
        elif current_sum < target:
            left += 1
        else:
            right -= 1
    return False
```

### Interview Tips
- Always consider if the array needs to be sorted first
- Use `nums[::-1]` for quick reversal
- Negative indices: `nums[-1]` accesses last element
- Two pointers work great for palindrome checking

---


## 🪟 Sliding Window

**Technique**: Maintain a window (subarray) of fixed or variable size, adjusting one end at a time.

### Core Built-ins

#### `itertools.accumulate()` - Prefix Sums
```python
from itertools import accumulate

# Generate running totals (prefix sums)
nums = [1, 2, 3, 4, 5]
prefix = [0] + list(accumulate(nums))
# Result: [0, 1, 3, 6, 10, 15]

# Sum of subarray nums[i:j] is prefix[j] - prefix[i]
def subarray_sum(nums, i, j):
    prefix = [0] + list(accumulate(nums))
    return prefix[j] - prefix[i]
```
**Time Complexity**: O(n) to generate, O(1) for range queries  
**Space Complexity**: O(n)

### Fixed-Size Sliding Window
```python
# Maximum sum of subarray of size k
def max_sum_subarray(nums, k):
    if len(nums) < k:
        return None
    
    # Calculate sum of first window
    window_sum = sum(nums[:k])
    max_sum = window_sum
    
    # Slide the window
    for i in range(k, len(nums)):
        window_sum += nums[i] - nums[i-k]
        max_sum = max(max_sum, window_sum)
    
    return max_sum
```

### Variable-Size Sliding Window
```python
from collections import deque

# Longest subarray with sum <= target
def longest_subarray_with_sum(nums, target):
    left = 0
    current_sum = 0
    max_length = 0
    
    for right in range(len(nums)):
        current_sum += nums[right]
        
        while current_sum > target:
            current_sum -= nums[left]
            left += 1
        
        max_length = max(max_length, right - left + 1)
    
    return max_length
```

### Using `collections.deque` for Dynamic Windows
```python
from collections import deque

# Sliding window maximum
def sliding_window_maximum(nums, k):
    dq = deque()  # Store indices
    result = []
    
    for i in range(len(nums)):
        # Remove elements outside window
        while dq and dq[0] <= i - k:
            dq.popleft()
        
        # Remove smaller elements
        while dq and nums[dq[-1]] <= nums[i]:
            dq.pop()
        
        dq.append(i)
        
        if i >= k - 1:
            result.append(nums[dq[0]])
    
    return result
```

### Interview Tips
- Use prefix sums for range sum queries
- `deque` provides O(1) operations at both ends
- Consider both fixed and variable window sizes
- Track window state efficiently (sum, max, min, etc.)

---

## 🗂️ Hashing (Dicts & Sets)

**Purpose**: Fast lookups, counting, and membership testing with average O(1) operations.

### Dictionary (`dict`)

#### Basic Operations
```python
# Frequency counting
def count_frequencies(items):
    freq = {}
    for item in items:
        freq[item] = freq.get(item, 0) + 1
    return freq

# Using setdefault
def group_by_length(words):
    groups = {}
    for word in words:
        groups.setdefault(len(word), []).append(word)
    return groups
```

#### Advanced Dictionary Patterns
```python
# Two Sum using dictionary
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

# Group anagrams
def group_anagrams(strs):
    groups = {}
    for s in strs:
        key = ''.join(sorted(s))
        groups.setdefault(key, []).append(s)
    return list(groups.values())
```

### Set (`set`)

#### Basic Operations
```python
# Remove duplicates
unique_items = set(items)

# Membership testing
def has_duplicate(nums):
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False

# Set operations
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

intersection = set1 & set2  # {3, 4}
union = set1 | set2         # {1, 2, 3, 4, 5, 6}
difference = set1 - set2    # {1, 2}
symmetric_diff = set1 ^ set2 # {1, 2, 5, 6}
```

### `collections.Counter` - Advanced Counting
```python
from collections import Counter

# Count frequencies
text = "hello world"
counter = Counter(text)
# Counter({'l': 3, 'o': 2, 'h': 1, 'e': 1, ' ': 1, 'w': 1, 'r': 1, 'd': 1})

# Most common elements
most_common = counter.most_common(3)  # [('l', 3), ('o', 2), ('h', 1)]

# Counter arithmetic
counter1 = Counter(['a', 'b', 'c', 'a'])
counter2 = Counter(['a', 'b', 'b'])
combined = counter1 + counter2  # Counter({'a': 3, 'b': 3, 'c': 1})

# Update counter
counter.update(['a', 'a', 'b'])
```

### `collections.defaultdict` - Default Values
```python
from collections import defaultdict

# Adjacency list for graphs
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)  # For undirected graph

# Group items by key
def group_by_first_letter(words):
    groups = defaultdict(list)
    for word in words:
        groups[word[0]].append(word)
    return dict(groups)

# Count nested items
def count_nested(data):
    counts = defaultdict(int)
    for item in data:
        counts[item] += 1
    return counts
```

### Interview Tips
- Use `dict.get(key, default)` to avoid KeyError
- `Counter` is perfect for frequency problems
- `defaultdict` eliminates key existence checks
- Sets provide O(1) average membership testing
- Hash collisions can degrade performance to O(n)

---


## 📚 Stack & Queue

### Stack using List
```python
# LIFO (Last In, First Out)
stack = []

# Push operation
stack.append(item)  # O(1)

# Pop operation
if stack:  # Always check if not empty
    item = stack.pop()  # O(1)

# Peek operation
if stack:
    top = stack[-1]  # O(1)

# Example: Valid Parentheses
def is_valid_parentheses(s):
    stack = []
    mapping = {')': '(', '}': '{', ']': '['}
    
    for char in s:
        if char in mapping:
            if not stack or stack.pop() != mapping[char]:
                return False
        else:
            stack.append(char)
    
    return not stack
```

### Queue using `collections.deque`
```python
from collections import deque

# FIFO (First In, First Out)
queue = deque()

# Enqueue operations
queue.append(item)      # Add to right - O(1)
queue.appendleft(item)  # Add to left - O(1)

# Dequeue operations
if queue:
    item = queue.popleft()  # Remove from left - O(1)
    item = queue.pop()      # Remove from right - O(1)

# Example: BFS traversal
def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    result = []
    
    while queue:
        node = queue.popleft()
        result.append(node)
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    
    return result
```

### Interview Tips
- **Never use `list.pop(0)`** - it's O(n)!
- Use `deque` for queues, `list` for stacks
- Always check if container is empty before popping
- Stack: DFS, expression evaluation, undo operations
- Queue: BFS, level-order traversal, scheduling

---

## 🏔️ Heap / Priority Queue

### `heapq` Module - Min Heap
```python
import heapq

# Create heap
heap = []
heapq.heappush(heap, item)  # O(log n)

# Convert list to heap
nums = [3, 1, 4, 1, 5]
heapq.heapify(nums)  # O(n) - in-place

# Pop minimum
if heap:
    min_item = heapq.heappop(heap)  # O(log n)

# Peek minimum
if heap:
    min_item = heap[0]  # O(1)

# Push and pop in one operation
new_min = heapq.heapreplace(heap, new_item)  # O(log n)
```

### Advanced Heap Operations
```python
# K largest elements
k_largest = heapq.nlargest(k, iterable)  # O(n log k)

# K smallest elements
k_smallest = heapq.nsmallest(k, iterable)  # O(n log k)

# Merge sorted iterables
merged = heapq.merge(iter1, iter2, iter3)  # O(n log k) where k is number of iterables
```

### Max Heap Simulation
```python
# Python only has min heap, simulate max heap with negative values
max_heap = []

# Push (negate the value)
heapq.heappush(max_heap, -value)

# Pop (negate the result)
if max_heap:
    max_value = -heapq.heappop(max_heap)
```

### Common Interview Problems
```python
# Kth Largest Element
def find_kth_largest(nums, k):
    # Method 1: Use min heap of size k
    heap = nums[:k]
    heapq.heapify(heap)
    
    for num in nums[k:]:
        if num > heap[0]:
            heapq.heapreplace(heap, num)
    
    return heap[0]

# Top K Frequent Elements
def top_k_frequent(nums, k):
    from collections import Counter
    count = Counter(nums)
    return heapq.nlargest(k, count.keys(), key=count.get)

# Merge K Sorted Lists
def merge_k_sorted_lists(lists):
    heap = []
    result = []
    
    # Initialize heap with first element from each list
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))
    
    while heap:
        val, list_idx, elem_idx = heapq.heappop(heap)
        result.append(val)
        
        # Add next element from the same list
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))
    
    return result
```

### Interview Tips
- Python's `heapq` is always a min heap
- Use negative values to simulate max heap
- `heapify()` is O(n), not O(n log n)
- Great for "top K" problems
- Consider heap for streaming data problems

---

## 🔍 Binary Search

### `bisect` Module
```python
import bisect

# Find insertion point
sorted_list = [1, 3, 4, 4, 6, 8]

# bisect_left: leftmost insertion point
pos = bisect.bisect_left(sorted_list, 4)  # Returns 2

# bisect_right: rightmost insertion point  
pos = bisect.bisect_right(sorted_list, 4)  # Returns 4
# bisect.bisect() is alias for bisect_right

# Insert while maintaining sorted order
bisect.insort(sorted_list, 5)  # O(n) due to list insertion
```

### Binary Search Applications
```python
# Count occurrences in sorted array
def count_occurrences(arr, target):
    left = bisect.bisect_left(arr, target)
    right = bisect.bisect_right(arr, target)
    return right - left

# Find range of target in sorted array
def search_range(nums, target):
    left = bisect.bisect_left(nums, target)
    if left == len(nums) or nums[left] != target:
        return [-1, -1]
    right = bisect.bisect_right(nums, target) - 1
    return [left, right]

# Search in rotated sorted array
def search_rotated(nums, target):
    left, right = 0, len(nums) - 1
    
    while left <= right:
        mid = (left + right) // 2
        
        if nums[mid] == target:
            return mid
        
        # Left half is sorted
        if nums[left] <= nums[mid]:
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        # Right half is sorted
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1
    
    return -1
```

### Custom Binary Search Template
```python
def binary_search_template(arr, target):
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = left + (right - left) // 2  # Avoid overflow
        
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1  # Not found

# Binary search on answer space
def sqrt_binary_search(x):
    if x < 2:
        return x
    
    left, right = 2, x // 2
    
    while left <= right:
        mid = left + (right - left) // 2
        square = mid * mid
        
        if square == x:
            return mid
        elif square < x:
            left = mid + 1
        else:
            right = mid - 1
    
    return right  # Floor of square root
```

### Interview Tips
- Array must be sorted for `bisect` operations
- `bisect_left` vs `bisect_right` for handling duplicates
- Use binary search on answer space for optimization problems
- Template: `left + (right - left) // 2` prevents overflow
- Time complexity: O(log n)

---


## 🧠 Dynamic Programming / Memoization

### `functools.lru_cache` - Automatic Memoization
```python
from functools import lru_cache

# Basic memoization
@lru_cache(maxsize=None)  # Unlimited cache size
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# With limited cache size
@lru_cache(maxsize=128)
def expensive_function(x, y):
    # Some expensive computation
    return x ** y + y ** x

# Python 3.9+ shorthand
from functools import cache

@cache  # Equivalent to @lru_cache(maxsize=None)
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n-1)
```

### Manual Memoization Patterns
```python
# Using dictionary for memoization
def climb_stairs(n, memo=None):
    if memo is None:
        memo = {}
    
    if n in memo:
        return memo[n]
    
    if n <= 2:
        return n
    
    memo[n] = climb_stairs(n-1, memo) + climb_stairs(n-2, memo)
    return memo[n]

# Bottom-up DP
def coin_change(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    
    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] = min(dp[i], dp[i - coin] + 1)
    
    return dp[amount] if dp[amount] != float('inf') else -1
```

### 2D DP Problems
```python
# Longest Common Subsequence
def longest_common_subsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    
    return dp[m][n]

# Edit Distance
@lru_cache(maxsize=None)
def edit_distance(s1, s2):
    if not s1:
        return len(s2)
    if not s2:
        return len(s1)
    
    if s1[0] == s2[0]:
        return edit_distance(s1[1:], s2[1:])
    
    return 1 + min(
        edit_distance(s1[1:], s2),      # Delete
        edit_distance(s1, s2[1:]),      # Insert
        edit_distance(s1[1:], s2[1:])   # Replace
    )
```

### Interview Tips
- Use `@lru_cache` for recursive solutions
- Clear cache with `function.cache_clear()`
- Consider space optimization for 2D DP
- Bottom-up often more efficient than top-down
- Identify overlapping subproblems and optimal substructure

---

## 🎯 Greedy Algorithms

### Sorting-Based Greedy
```python
# Activity Selection Problem
def activity_selection(activities):
    # Sort by end time
    activities.sort(key=lambda x: x[1])
    
    selected = [activities[0]]
    last_end = activities[0][1]
    
    for start, end in activities[1:]:
        if start >= last_end:
            selected.append((start, end))
            last_end = end
    
    return selected

# Fractional Knapsack
def fractional_knapsack(items, capacity):
    # Sort by value-to-weight ratio
    items.sort(key=lambda x: x[1]/x[0], reverse=True)
    
    total_value = 0
    for weight, value in items:
        if capacity >= weight:
            total_value += value
            capacity -= weight
        else:
            total_value += value * (capacity / weight)
            break
    
    return total_value
```

### Heap-Based Greedy
```python
import heapq

# Meeting Rooms II - Minimum conference rooms
def min_meeting_rooms(intervals):
    if not intervals:
        return 0
    
    # Sort by start time
    intervals.sort(key=lambda x: x[0])
    
    # Min heap to track end times
    heap = []
    
    for start, end in intervals:
        # If room is available, reuse it
        if heap and heap[0] <= start:
            heapq.heappop(heap)
        
        heapq.heappush(heap, end)
    
    return len(heap)

# Task Scheduler
def least_interval(tasks, n):
    from collections import Counter
    
    count = Counter(tasks)
    max_count = max(count.values())
    max_count_tasks = sum(1 for c in count.values() if c == max_count)
    
    return max(len(tasks), (max_count - 1) * (n + 1) + max_count_tasks)
```

### String Greedy Problems
```python
# Remove K Digits
def remove_k_digits(num, k):
    stack = []
    
    for digit in num:
        while k > 0 and stack and stack[-1] > digit:
            stack.pop()
            k -= 1
        stack.append(digit)
    
    # Remove remaining digits from end
    while k > 0:
        stack.pop()
        k -= 1
    
    result = ''.join(stack).lstrip('0')
    return result if result else '0'

# Gas Station
def can_complete_circuit(gas, cost):
    total_tank = 0
    current_tank = 0
    start = 0
    
    for i in range(len(gas)):
        total_tank += gas[i] - cost[i]
        current_tank += gas[i] - cost[i]
        
        if current_tank < 0:
            start = i + 1
            current_tank = 0
    
    return start if total_tank >= 0 else -1
```

### Interview Tips
- Greedy works when local optimal leads to global optimal
- Often involves sorting by some criteria
- Use heaps for dynamic selection problems
- Prove correctness with exchange argument
- Common patterns: interval scheduling, huffman coding, MST

---

## 🌳 Graphs / Trees

### Graph Representation
```python
from collections import defaultdict, deque

# Adjacency List
def build_graph(edges, directed=False):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        if not directed:
            graph[v].append(u)
    return graph

# Adjacency Matrix
def build_matrix(n, edges):
    matrix = [[0] * n for _ in range(n)]
    for u, v in edges:
        matrix[u][v] = 1
        matrix[v][u] = 1  # For undirected
    return matrix
```

### Graph Traversal
```python
# DFS - Recursive
def dfs_recursive(graph, node, visited=None):
    if visited is None:
        visited = set()
    
    visited.add(node)
    result = [node]
    
    for neighbor in graph[node]:
        if neighbor not in visited:
            result.extend(dfs_recursive(graph, neighbor, visited))
    
    return result

# DFS - Iterative
def dfs_iterative(graph, start):
    visited = set()
    stack = [start]
    result = []
    
    while stack:
        node = stack.pop()
        if node not in visited:
            visited.add(node)
            result.append(node)
            # Add neighbors in reverse order for consistent ordering
            for neighbor in reversed(graph[node]):
                if neighbor not in visited:
                    stack.append(neighbor)
    
    return result

# BFS
def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    result = []
    
    while queue:
        node = queue.popleft()
        result.append(node)
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    
    return result
```

### Advanced Graph Algorithms
```python
# Topological Sort (Kahn's Algorithm)
def topological_sort(graph, in_degree):
    queue = deque([node for node in in_degree if in_degree[node] == 0])
    result = []
    
    while queue:
        node = queue.popleft()
        result.append(node)
        
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return result if len(result) == len(in_degree) else []

# Detect Cycle in Directed Graph
def has_cycle_directed(graph):
    WHITE, GRAY, BLACK = 0, 1, 2
    color = defaultdict(int)
    
    def dfs(node):
        if color[node] == GRAY:
            return True  # Back edge found
        if color[node] == BLACK:
            return False
        
        color[node] = GRAY
        for neighbor in graph[node]:
            if dfs(neighbor):
                return True
        color[node] = BLACK
        return False
    
    for node in graph:
        if color[node] == WHITE:
            if dfs(node):
                return True
    return False

# Union-Find (Disjoint Set)
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]
    
    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        
        # Union by rank
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        return True
```

### Tree Algorithms
```python
# Tree traversals
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def inorder_traversal(root):
    result = []
    
    def inorder(node):
        if node:
            inorder(node.left)
            result.append(node.val)
            inorder(node.right)
    
    inorder(root)
    return result

def level_order_traversal(root):
    if not root:
        return []
    
    result = []
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        level = []
        
        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        
        result.append(level)
    
    return result
```

### Interview Tips
- Use `defaultdict(list)` for adjacency lists
- BFS for shortest path in unweighted graphs
- DFS for cycle detection and topological sort
- Union-Find for dynamic connectivity problems
- Consider both recursive and iterative approaches
- Watch out for disconnected components

---


## 🔄 Backtracking / Combinatorics

### `itertools` Module - Powerful Iteration Tools

#### Combinations and Permutations
```python
from itertools import combinations, permutations, product

# Combinations (order doesn't matter)
list(combinations([1, 2, 3, 4], 2))
# [(1, 2), (1, 3), (1, 4), (2, 3), (2, 4), (3, 4)]

# Permutations (order matters)
list(permutations([1, 2, 3], 2))
# [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]

# Cartesian product
list(product([1, 2], ['a', 'b']))
# [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]

# Combinations with replacement
from itertools import combinations_with_replacement
list(combinations_with_replacement([1, 2, 3], 2))
# [(1, 1), (1, 2), (1, 3), (2, 2), (2, 3), (3, 3)]
```

#### Advanced Itertools
```python
from itertools import chain, cycle, groupby, islice, takewhile, dropwhile

# Chain - flatten iterables
list(chain([1, 2], [3, 4], [5, 6]))  # [1, 2, 3, 4, 5, 6]

# Cycle - infinite repetition
cycle_iter = cycle([1, 2, 3])
list(islice(cycle_iter, 7))  # [1, 2, 3, 1, 2, 3, 1]

# Groupby - group consecutive elements
data = [1, 1, 2, 2, 2, 3, 1, 1]
[(k, list(g)) for k, g in groupby(data)]
# [(1, [1, 1]), (2, [2, 2, 2]), (3, [3]), (1, [1, 1])]

# Takewhile and dropwhile
list(takewhile(lambda x: x < 5, [1, 3, 6, 4, 1]))  # [1, 3]
list(dropwhile(lambda x: x < 5, [1, 3, 6, 4, 1]))  # [6, 4, 1]
```

### Manual Backtracking Patterns
```python
# Generate all subsets
def generate_subsets(nums):
    result = []
    
    def backtrack(start, path):
        result.append(path[:])  # Add current subset
        
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()  # Backtrack
    
    backtrack(0, [])
    return result

# Generate all permutations
def generate_permutations(nums):
    result = []
    
    def backtrack(path):
        if len(path) == len(nums):
            result.append(path[:])
            return
        
        for num in nums:
            if num not in path:
                path.append(num)
                backtrack(path)
                path.pop()
    
    backtrack([])
    return result

# N-Queens problem
def solve_n_queens(n):
    result = []
    board = ['.' * n for _ in range(n)]
    
    def is_safe(row, col):
        # Check column
        for i in range(row):
            if board[i][col] == 'Q':
                return False
        
        # Check diagonals
        for i, j in zip(range(row-1, -1, -1), range(col-1, -1, -1)):
            if board[i][j] == 'Q':
                return False
        
        for i, j in zip(range(row-1, -1, -1), range(col+1, n)):
            if board[i][j] == 'Q':
                return False
        
        return True
    
    def backtrack(row):
        if row == n:
            result.append(board[:])
            return
        
        for col in range(n):
            if is_safe(row, col):
                board[row] = board[row][:col] + 'Q' + board[row][col+1:]
                backtrack(row + 1)
                board[row] = board[row][:col] + '.' + board[row][col+1:]
    
    backtrack(0)
    return result
```

### Mathematical Functions
```python
import math

# Combinatorics
math.comb(10, 3)    # 120 - combinations (n choose k)
math.perm(10, 3)    # 720 - permutations (nPk)
math.factorial(5)   # 120 - factorial

# Common math operations
math.gcd(48, 18)    # 6 - greatest common divisor
math.lcm(4, 6)      # 12 - least common multiple (Python 3.9+)
math.sqrt(16)       # 4.0 - square root
math.pow(2, 3)      # 8.0 - power
math.log(8, 2)      # 3.0 - logarithm base 2

# Useful constants
math.pi             # 3.141592653589793
math.e              # 2.718281828459045
math.inf            # infinity
math.nan            # not a number
```

### Interview Tips
- Use `itertools` for generating combinations/permutations
- Manual backtracking gives more control
- Always consider pruning to optimize
- Use `math.comb()` for counting without generation
- Remember to backtrack (undo changes)

---

## 🔤 String Manipulation

### Basic String Operations
```python
# String methods
s = "Hello World"

# Case operations
s.upper()           # "HELLO WORLD"
s.lower()           # "hello world"
s.capitalize()      # "Hello world"
s.title()           # "Hello World"
s.swapcase()        # "hELLO wORLD"

# Checking string properties
s.isalpha()         # False (contains space)
s.isdigit()         # False
s.isalnum()         # False
s.isspace()         # False
"123".isdigit()     # True

# Searching and testing
s.startswith("Hello")   # True
s.endswith("World")     # True
s.find("World")         # 6 (returns -1 if not found)
s.index("World")        # 6 (raises ValueError if not found)
s.count("l")            # 3
```

### String Splitting and Joining
```python
# Splitting
sentence = "apple,banana,cherry"
words = sentence.split(",")         # ["apple", "banana", "cherry"]
words = sentence.split(",", 1)      # ["apple", "banana,cherry"] - max split

text = "hello world python"
words = text.split()                # ["hello", "world", "python"] - split on whitespace

# Joining
",".join(["a", "b", "c"])          # "a,b,c"
" ".join(["hello", "world"])       # "hello world"

# Partition and rpartition
email = "user@domain.com"
user, sep, domain = email.partition("@")  # ("user", "@", "domain.com")
```

### String Formatting
```python
# f-strings (Python 3.6+)
name, age = "Alice", 30
f"Hello {name}, you are {age} years old"

# Format method
"Hello {}, you are {} years old".format(name, age)
"Hello {name}, you are {age} years old".format(name=name, age=age)

# Old-style formatting
"Hello %s, you are %d years old" % (name, age)
```

### Advanced String Operations
```python
# String replacement
text = "hello world hello"
text.replace("hello", "hi")         # "hi world hi"
text.replace("hello", "hi", 1)      # "hi world hello" - replace only first

# Strip operations
text = "  hello world  "
text.strip()                        # "hello world"
text.lstrip()                       # "hello world  "
text.rstrip()                       # "  hello world"
text.strip("h ")                    # "ello world" - strip specific characters

# Padding and alignment
"hello".ljust(10, "*")              # "hello*****"
"hello".rjust(10, "*")              # "*****hello"
"hello".center(10, "*")             # "**hello***"
"42".zfill(5)                       # "00042"
```

### String Algorithms
```python
# Check if string is palindrome
def is_palindrome(s):
    # Clean string: keep only alphanumeric, convert to lowercase
    cleaned = ''.join(c.lower() for c in s if c.isalnum())
    return cleaned == cleaned[::-1]

# Longest common prefix
def longest_common_prefix(strs):
    if not strs:
        return ""
    
    prefix = strs[0]
    for s in strs[1:]:
        while not s.startswith(prefix):
            prefix = prefix[:-1]
            if not prefix:
                return ""
    return prefix

# Group anagrams
def group_anagrams(strs):
    from collections import defaultdict
    groups = defaultdict(list)
    
    for s in strs:
        key = ''.join(sorted(s))
        groups[key].append(s)
    
    return list(groups.values())

# String compression
def compress_string(s):
    if not s:
        return ""
    
    result = []
    count = 1
    
    for i in range(1, len(s)):
        if s[i] == s[i-1]:
            count += 1
        else:
            result.append(s[i-1] + str(count))
            count = 1
    
    result.append(s[-1] + str(count))
    compressed = ''.join(result)
    return compressed if len(compressed) < len(s) else s
```

### Regular Expressions (Advanced)
```python
import re

# Basic patterns
pattern = r'\d+'                    # One or more digits
text = "I have 123 apples and 456 oranges"
numbers = re.findall(pattern, text) # ['123', '456']

# Common patterns
email_pattern = r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b'
phone_pattern = r'\b\d{3}-\d{3}-\d{4}\b'

# Replace with regex
text = re.sub(r'\d+', 'X', text)    # "I have X apples and X oranges"
```

### Interview Tips
- Strings are immutable in Python
- Use `''.join()` for efficient string concatenation
- `str.find()` returns -1, `str.index()` raises exception
- Consider using regex for complex pattern matching
- Remember string slicing: `s[::-1]` reverses string

---

## 🔢 Mathematical Operations

### `math` Module
```python
import math

# Basic operations
math.ceil(4.3)      # 5 - ceiling
math.floor(4.7)     # 4 - floor
math.trunc(4.7)     # 4 - truncate towards zero
round(4.5)          # 4 - round to nearest even (banker's rounding)
abs(-5)             # 5 - absolute value

# Power and logarithm
math.pow(2, 3)      # 8.0 - power
math.sqrt(16)       # 4.0 - square root
math.log(8, 2)      # 3.0 - log base 2
math.log10(100)     # 2.0 - log base 10
math.log(math.e)    # 1.0 - natural log

# Trigonometry
math.sin(math.pi/2) # 1.0
math.cos(0)         # 1.0
math.tan(math.pi/4) # 1.0

# Number theory
math.gcd(48, 18)    # 6 - greatest common divisor
math.lcm(4, 6)      # 12 - least common multiple (Python 3.9+)
math.factorial(5)   # 120
```

### `fractions` Module - Exact Rational Numbers
```python
from fractions import Fraction

# Create fractions
f1 = Fraction(1, 3)         # 1/3
f2 = Fraction(0.25)         # 1/4
f3 = Fraction('0.125')      # 1/8

# Arithmetic operations
f1 + f2                     # Fraction(7, 12)
f1 * f2                     # Fraction(1, 12)
f1 / f2                     # Fraction(4, 3)

# Convert to decimal
float(f1)                   # 0.3333333333333333

# Useful for exact calculations
Fraction(1, 3) + Fraction(1, 6)  # Fraction(1, 2) - exact result
```

### `decimal` Module - Precise Decimal Arithmetic
```python
from decimal import Decimal, getcontext

# Set precision
getcontext().prec = 28

# Create decimals
d1 = Decimal('0.1')
d2 = Decimal('0.2')
d3 = d1 + d2                # Decimal('0.3') - exact!

# Compare with float
0.1 + 0.2                   # 0.30000000000000004
float(d3)                   # 0.3

# Financial calculations
price = Decimal('19.99')
tax_rate = Decimal('0.08')
total = price * (1 + tax_rate)  # Decimal('21.5892')
```

### `statistics` Module
```python
import statistics

data = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Central tendency
statistics.mean(data)       # 5.0 - arithmetic mean
statistics.median(data)     # 5 - middle value
statistics.mode([1,1,2,3])  # 1 - most common value

# Spread
statistics.stdev(data)      # 2.738... - standard deviation
statistics.variance(data)   # 7.5 - variance
statistics.pstdev(data)     # 2.581... - population standard deviation
```

### `random` Module - Random Numbers
```python
import random

# Basic random operations
random.random()             # Random float [0.0, 1.0)
random.randint(1, 10)       # Random integer [1, 10]
random.uniform(1.0, 10.0)   # Random float [1.0, 10.0)
random.choice([1, 2, 3])    # Random element from sequence

# Sampling
random.sample([1,2,3,4,5], 3)   # Random sample of 3 elements
random.choices([1,2,3], k=5)    # Random choices with replacement

# Shuffling
data = [1, 2, 3, 4, 5]
random.shuffle(data)        # Shuffle in-place

# Set seed for reproducibility
random.seed(42)
```

### Number Theory Algorithms
```python
# Check if prime
def is_prime(n):
    if n < 2:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    
    for i in range(3, int(math.sqrt(n)) + 1, 2):
        if n % i == 0:
            return False
    return True

# Sieve of Eratosthenes
def sieve_of_eratosthenes(n):
    is_prime = [True] * (n + 1)
    is_prime[0] = is_prime[1] = False
    
    for i in range(2, int(math.sqrt(n)) + 1):
        if is_prime[i]:
            for j in range(i * i, n + 1, i):
                is_prime[j] = False
    
    return [i for i in range(2, n + 1) if is_prime[i]]

# Extended Euclidean Algorithm
def extended_gcd(a, b):
    if a == 0:
        return b, 0, 1
    
    gcd, x1, y1 = extended_gcd(b % a, a)
    x = y1 - (b // a) * x1
    y = x1
    
    return gcd, x, y

# Fast exponentiation
def fast_power(base, exp, mod=None):
    result = 1
    base = base % mod if mod else base
    
    while exp > 0:
        if exp % 2 == 1:
            result = (result * base) % mod if mod else result * base
        exp = exp >> 1
        base = (base * base) % mod if mod else base * base
    
    return result
```

### Interview Tips
- Use `math.gcd()` for greatest common divisor problems
- `Fraction` for exact rational arithmetic
- `Decimal` for financial calculations
- Be careful with floating-point precision
- `random.seed()` for reproducible results in testing

---


## 🔄 Advanced Iteration

### `functools` Module - Higher-Order Functions
```python
from functools import reduce, partial

# Reduce - apply function cumulatively
numbers = [1, 2, 3, 4, 5]
sum_all = reduce(lambda x, y: x + y, numbers)  # 15
product = reduce(lambda x, y: x * y, numbers)  # 120

# Find maximum
max_val = reduce(lambda x, y: x if x > y else y, numbers)  # 5

# Partial - create specialized functions
def multiply(x, y):
    return x * y

double = partial(multiply, 2)  # Fix first argument to 2
double(5)  # 10

# Practical example: sorting with custom key
from functools import partial
students = [('Alice', 85), ('Bob', 90), ('Charlie', 78)]
sort_by_grade = partial(sorted, key=lambda x: x[1])
sorted_students = sort_by_grade(students, reverse=True)
```

### `operator` Module - Function Equivalents
```python
import operator

# Arithmetic operators as functions
operator.add(2, 3)          # 5 - equivalent to 2 + 3
operator.mul(4, 5)          # 20 - equivalent to 4 * 5
operator.truediv(10, 3)     # 3.333... - equivalent to 10 / 3

# Comparison operators
operator.lt(2, 3)           # True - equivalent to 2 < 3
operator.eq(2, 2)           # True - equivalent to 2 == 2

# Item and attribute getters
from operator import itemgetter, attrgetter

# Sort by multiple keys
students = [('Alice', 85, 'A'), ('Bob', 90, 'B'), ('Charlie', 78, 'C')]
sorted(students, key=itemgetter(1))  # Sort by grade
sorted(students, key=itemgetter(1, 0))  # Sort by grade, then name

# Method caller
from operator import methodcaller
upper_case = methodcaller('upper')
upper_case('hello')  # 'HELLO'
```

### Advanced Iteration Patterns
```python
# Zip with different lengths
from itertools import zip_longest

list1 = [1, 2, 3]
list2 = ['a', 'b']
list(zip_longest(list1, list2, fillvalue='X'))  # [(1, 'a'), (2, 'b'), (3, 'X')]

# Enumerate with custom start
for i, val in enumerate(['a', 'b', 'c'], start=1):
    print(f"{i}: {val}")  # 1: a, 2: b, 3: c

# Pairwise iteration (Python 3.10+)
from itertools import pairwise
list(pairwise([1, 2, 3, 4]))  # [(1, 2), (2, 3), (3, 4)]

# Custom pairwise for older Python
def pairwise_custom(iterable):
    a, b = iter(iterable), iter(iterable)
    next(b, None)
    return zip(a, b)

# Sliding window
def sliding_window(iterable, n):
    from itertools import islice
    it = iter(iterable)
    window = list(islice(it, n))
    if len(window) == n:
        yield tuple(window)
    for x in it:
        window = window[1:] + [x]
        yield tuple(window)

list(sliding_window([1, 2, 3, 4, 5], 3))  # [(1, 2, 3), (2, 3, 4), (3, 4, 5)]
```

### Generator Expressions and Comprehensions
```python
# Generator expressions (memory efficient)
squares_gen = (x**2 for x in range(1000000))  # Lazy evaluation
sum_of_squares = sum(squares_gen)

# List comprehensions with conditions
even_squares = [x**2 for x in range(10) if x % 2 == 0]

# Dictionary comprehensions
word_lengths = {word: len(word) for word in ['hello', 'world', 'python']}

# Set comprehensions
unique_lengths = {len(word) for word in ['hello', 'world', 'python']}

# Nested comprehensions
matrix = [[i*j for j in range(3)] for i in range(3)]
flattened = [item for row in matrix for item in row]
```

---

## 🛠️ System & Utilities

### `sys` Module - System Information
```python
import sys

# Command line arguments
sys.argv  # List of command line arguments

# Python version and platform
sys.version_info  # Version information
sys.platform      # Platform identifier

# Memory and performance
sys.getsizeof(object)  # Size of object in bytes
sys.getrecursionlimit()  # Current recursion limit
sys.setrecursionlimit(10000)  # Set recursion limit

# Module information
sys.modules  # Dictionary of loaded modules
sys.path     # Module search path

# Exit program
sys.exit(0)  # Exit with status code
```

### `copy` Module - Object Copying
```python
import copy

# Shallow copy
original = [[1, 2, 3], [4, 5, 6]]
shallow = copy.copy(original)
shallow[0][0] = 'X'  # Modifies original too!

# Deep copy
deep = copy.deepcopy(original)
deep[0][0] = 'Y'  # Original unchanged

# For simple cases
shallow_list = original[:]  # Shallow copy of list
shallow_dict = dict.copy()  # Shallow copy of dict
```

### `collections` Extended
```python
from collections import namedtuple, OrderedDict, ChainMap

# Named tuples - structured data
Point = namedtuple('Point', ['x', 'y'])
p = Point(1, 2)
print(p.x, p.y)  # 1 2

# Ordered dictionary (insertion order preserved)
# Note: Regular dict preserves order in Python 3.7+
od = OrderedDict([('a', 1), ('b', 2), ('c', 3)])

# ChainMap - multiple mappings as single unit
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 3, 'c': 4}
combined = ChainMap(dict1, dict2)
combined['b']  # 2 (from first dict)
```

### File and Path Operations
```python
import os
import os.path

# Path operations
os.path.join('folder', 'subfolder', 'file.txt')  # Platform-independent paths
os.path.dirname('/path/to/file.txt')  # '/path/to'
os.path.basename('/path/to/file.txt')  # 'file.txt'
os.path.splitext('file.txt')  # ('file', '.txt')

# Check path properties
os.path.exists('file.txt')
os.path.isfile('file.txt')
os.path.isdir('folder')

# Modern pathlib (Python 3.4+)
from pathlib import Path

path = Path('folder') / 'subfolder' / 'file.txt'
path.exists()
path.is_file()
path.parent  # Parent directory
path.suffix  # File extension
```

---

## 📊 Time & Space Complexity Reference

### Data Structure Operations

#### List Operations
| Operation | Average Case | Worst Case | Notes |
|-----------|--------------|------------|-------|
| Access `l[i]` | O(1) | O(1) | Direct indexing |
| Append `l.append(x)` | O(1) | O(1) | Amortized due to resizing |
| Insert `l.insert(i, x)` | O(n) | O(n) | Requires shifting elements |
| Delete `del l[i]` | O(n) | O(n) | Requires shifting elements |
| Search `x in l` | O(n) | O(n) | Linear search |
| Sort `l.sort()` | O(n log n) | O(n log n) | Timsort algorithm |
| Reverse `l.reverse()` | O(n) | O(n) | In-place reversal |

#### Dictionary Operations
| Operation | Average Case | Worst Case | Notes |
|-----------|--------------|------------|-------|
| Access `d[key]` | O(1) | O(n) | Hash table lookup |
| Insert `d[key] = val` | O(1) | O(n) | Hash table insertion |
| Delete `del d[key]` | O(1) | O(n) | Hash table deletion |
| Search `key in d` | O(1) | O(n) | Hash table lookup |

#### Set Operations
| Operation | Average Case | Worst Case | Notes |
|-----------|--------------|------------|-------|
| Add `s.add(x)` | O(1) | O(n) | Hash table insertion |
| Remove `s.remove(x)` | O(1) | O(n) | Hash table deletion |
| Search `x in s` | O(1) | O(n) | Hash table lookup |
| Union `s1 \| s2` | O(len(s1) + len(s2)) | O(len(s1) * len(s2)) | Set operation |
| Intersection `s1 & s2` | O(min(len(s1), len(s2))) | O(len(s1) * len(s2)) | Set operation |

### Algorithm Complexities

#### Sorting Algorithms
| Algorithm | Best Case | Average Case | Worst Case | Space | Stable |
|-----------|-----------|--------------|------------|-------|--------|
| Timsort (Python default) | O(n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

#### Search Algorithms
| Algorithm | Best Case | Average Case | Worst Case | Space | Requirements |
|-----------|-----------|--------------|------------|-------|--------------|
| Linear Search | O(1) | O(n) | O(n) | O(1) | None |
| Binary Search | O(1) | O(log n) | O(log n) | O(1) | Sorted array |
| Hash Table | O(1) | O(1) | O(n) | O(n) | Hash function |

#### Graph Algorithms
| Algorithm | Time Complexity | Space Complexity | Use Case |
|-----------|-----------------|------------------|----------|
| DFS | O(V + E) | O(V) | Cycle detection, topological sort |
| BFS | O(V + E) | O(V) | Shortest path (unweighted) |
| Dijkstra | O((V + E) log V) | O(V) | Shortest path (weighted) |
| Union-Find | O(α(n)) | O(n) | Dynamic connectivity |

### Space Complexity Guidelines

#### Memory Usage
- **Integers**: ~28 bytes + 4 bytes per digit
- **Strings**: ~50 bytes + 1 byte per character
- **Lists**: ~56 bytes + 8 bytes per element
- **Dictionaries**: ~240 bytes + ~24 bytes per key-value pair
- **Sets**: Similar to dictionaries

#### Optimization Tips
1. **Use generators** instead of lists for large datasets
2. **Use `__slots__`** in classes to reduce memory overhead
3. **Use `array.array`** for numeric data instead of lists
4. **Use `collections.deque`** for queues instead of lists
5. **Use `bisect`** for maintaining sorted order instead of sorting repeatedly

---

## 🎯 Interview Success Tips

### Problem-Solving Strategy
1. **Understand the problem** - Ask clarifying questions
2. **Think about edge cases** - Empty inputs, single elements, duplicates
3. **Choose the right data structure** - Use this cheat sheet as reference
4. **Start with brute force** - Then optimize
5. **Trace through examples** - Verify your logic
6. **Consider time/space tradeoffs** - Sometimes space for time is worth it

### Common Patterns Recognition
- **Two pointers**: Sorted arrays, palindromes, pair problems
- **Sliding window**: Subarray/substring problems with constraints
- **Hash maps**: Frequency counting, lookups, caching
- **Stack**: Parentheses, monotonic problems, DFS
- **Queue**: BFS, level-order traversal
- **Heap**: Top K problems, merge operations
- **Binary search**: Sorted arrays, search space optimization
- **DP**: Optimization problems, overlapping subproblems
- **Backtracking**: Generate all possibilities, constraint satisfaction

### Code Quality Checklist
- ✅ Handle edge cases (empty inputs, None values)
- ✅ Use meaningful variable names
- ✅ Add comments for complex logic
- ✅ Consider integer overflow (rare in Python)
- ✅ Validate input assumptions
- ✅ Use appropriate data structures
- ✅ Optimize for the expected input size

---

## 📚 Quick Reference Summary

### Most Important Modules
```python
# Essential imports for interviews
from collections import defaultdict, Counter, deque
from functools import lru_cache
import heapq
import bisect
from itertools import combinations, permutations
import math
```

### Time Complexity Cheat Sheet
- **O(1)**: Hash operations, array access, stack/queue operations
- **O(log n)**: Binary search, heap operations
- **O(n)**: Linear search, single pass algorithms
- **O(n log n)**: Efficient sorting, divide and conquer
- **O(n²)**: Nested loops, bubble sort
- **O(2ⁿ)**: Recursive algorithms without memoization

### Space Complexity Cheat Sheet
- **O(1)**: In-place algorithms, constant extra space
- **O(log n)**: Recursive call stack (balanced trees)
- **O(n)**: Hash tables, additional arrays, memoization
- **O(n²)**: 2D arrays, adjacency matrices

unicodedata (Unicode utilities)
│
├── Character Info
│   ├── name(ch)         
│   │   e.g. name("😊") → "SMILING FACE WITH SMILING EYES"
│   ├── lookup(name)     
│   │   e.g. lookup("LATIN CAPITAL LETTER A") → "A"
│   └── unidata_version  
│       e.g. unidata_version → "15.0.0"
│
├── Text Properties
│   ├── category(ch)     
│   │   e.g. category("A") → "Lu" (Letter, uppercase)
│   ├── bidirectional(ch)
│   │   e.g. bidirectional("א") → "R" (Right-to-Left)
│   ├── combining(ch)    
│   │   e.g. combining("\u0301") → 230 (combining acute accent)
│   └── mirrored(ch)     
│       e.g. mirrored("(") → 1   ; mirrored("A") → 0
│
├── Normalization
│   └── normalize(form, s) 
│       e.g. "é" == "e\u0301" → False  
│       normalize("NFC", "e\u0301") == "é" → True
│
├── Numbers
│   ├── decimal(ch)      
│   │   e.g. decimal("9") → 9
│   ├── digit(ch)        
│   │   e.g. digit("②") → 2
│   └── numeric(ch)      
│       e.g. numeric("四") → 4.0  
│            numeric("⅔") → 0.666...
│
└── Layout / Display
    └── east_asian_width(ch) 
        e.g. east_asian_width("A") → "Na" (Narrow)  
             east_asian_width("你") → "W"  (Wide)  
             east_asian_width("｡") → "H"  (Halfwidth)

---

*Happy coding! 🚀*

**Remember**: Practice makes perfect. Use this cheat sheet as a reference, but make sure to understand the underlying concepts and practice implementing these algorithms yourself.

