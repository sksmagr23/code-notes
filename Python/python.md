# **Python**

## Core Syntax & DSA Fundamentals

### Variables, Numbers & Control Flow

> ### Variables, Division & Unpacking

```python
import math

def basics_and_numbers():
    # Multiple assignment & tuple swapping (no temp variable needed)
    a, b = 10, 20
    a, b = b, a                                 # a = 20, b = 10

    # Starred (extended) unpacking
    first, *mid, last = [1, 2, 3, 4, 5]         # first=1, mid=[2, 3, 4], last=5

    # Identity check for None (ALWAYS use 'is' / 'is not', never '==')
    node = None
    if node is None:
        pass

    # Python ints have arbitrary precision (NO 32/64-bit integer overflow!)
    huge = 10 ** 100

    # Infinity constants for min/max initialization
    pos_inf = float("inf")
    neg_inf = float("-inf")

    # Division & Modulo GOTCHAS (Crucial when translating from C++!)
    print(7 / 2)                                # 3.5  (true float division)
    print(7 // 2)                               # 3    (floor division)

    # PITFALL: '//' floors toward -infinity, whereas C++ '/' truncates toward 0!
    print(-7 // 2)                              # -4 in Python! (C++ gives -3)
    print(int(-7 / 2))                          # -3 (truncate toward zero — use this in LeetCode!)
    print(math.trunc(-7 / 2))                   # -3 (safe even for very large ints)

    # Ceiling integer division (exact, avoids float precision bugs)
    a, b = 17, 5
    ceil_div = (a + b - 1) // b                 # 4  (or -(a // -b))

    # Quotient and remainder together
    q, r = divmod(17, 5)                        # q = 3, r = 2

    # Fast Modular Exponentiation: (base^exp) % mod in O(log exp)
    MOD = 10**9 + 7
    ans = pow(2, 10**18, MOD)                   # Built-in binary exponentiation!
    mod_inv = pow(3, MOD - 2, MOD)              # Modular inverse (Fermat's Little Theorem, MOD prime)
    mod_inv_py38 = pow(3, -1, MOD)              # Direct modular inverse in Python 3.8+ (works when gcd(a, m)==1)
```

> ### Loops, Iterators & Comprehensions

```python
def control_flow():
    nums = [10, 20, 30, 40]

    # Standard ranges
    for i in range(len(nums)):                  # 0, 1, 2, 3
        pass
    for i in range(1, 10, 2):                   # 1, 3, 5, 7, 9 (start, stop, step)
        pass
    for i in range(len(nums) - 1, -1, -1):      # 3, 2, 1, 0 (reverse index loop)
        pass

    # Idiomatic iteration
    for idx, val in enumerate(nums, start=0):   # Index + value together
        pass
    for x in reversed(nums):                    # Reverse iterator in O(1) extra space
        pass

    names = ["alice", "bob"]
    scores = [95, 88]
    for name, score in zip(names, scores):      # Parallel iteration (stops at shortest)
        pass

    # Transpose a 2D matrix in one line using zip(*matrix)
    grid = [[1, 2, 3], [4, 5, 6]]
    transposed = [list(col) for col in zip(*grid)]  # [[1, 4], [2, 5], [3, 6]]

    # Ternary conditional & Walrus operator (:=, Python 3.8+)
    status = "even" if len(nums) % 2 == 0 else "odd"
    if (n := len(nums)) > 2:
        print(f"Length is {n}")

    # Short-circuit quantifiers (generator expressions avoid extra list memory)
    all_pos = all(x > 0 for x in nums)          # True
    has_thirty = any(x == 30 for x in nums)     # True
```

> ### Fast I/O & Recursion Limit (Competitive Programming / OAs)

```python
import sys

def cp_setup():
    # Python's default recursion limit is 1000 — increase for deep DFS / Trees!
    sys.setrecursionlimit(10**6)

    # Fast line-by-line input (much faster than built-in input())
    input = sys.stdin.readline

    # Typical CP input parsing patterns:
    # n = int(input())
    # a, b = map(int, input().split())
    # arr = list(map(int, input().split()))
    # s = input().strip()                       # Always .strip() newline with stdin.readline!

    # Ultra-fast bulk read of entire stdin at once:
    # data = sys.stdin.read().split()
    # it = iter(data)
    # n, m = int(next(it)), int(next(it))
```

---

## Built-in Data Structures (DSA)

> ### Lists (Dynamic Arrays & Stacks)

```python
def lists_demo():
    v = [1, 2, 3]
    zeros = [0] * 5                             # [0, 0, 0, 0, 0]

    # CRITICAL 2D LIST PITFALL:
    n, m = 3, 4
    # WRONG: bad = [[0] * m] * n                # All rows alias the SAME list object!
    grid = [[0] * m for _ in range(n)]          # CORRECT: independent rows
    dp3d = [[[-1] * 2 for _ in range(m)] for _ in range(n)]

    # Stack / Dynamic Array operations
    v.append(4)                                 # Push back — O(1) amortized
    last = v.pop()                              # Pop back & return — O(1)
    first = v.pop(0)                            # Pop at index 0 — O(N)! (Use collections.deque instead!)
    v.insert(1, 99)                             # Insert at index 1 — O(N)
    v.extend([5, 6, 7])                         # Append iterable in-place — O(K)
    v.remove(99)                                # Remove first occurrence of value — O(N) (ValueError if absent)

    # Indexing & Slicing (creates shallow copy of slice)
    print(v[-1], v[-2])                         # Last & second-last elements
    sub = v[1:4]                                # Elements at indices 1, 2, 3 -> [l, r)
    rev = v[::-1]                               # Reversed copy — O(N)
    every_second = v[::2]                       # Step = 2
    shallow_copy = v[:]                         # Or v.copy()

    v.reverse()                                 # In-place reverse — O(N)
    idx = v.index(5)                            # First index of 5 — O(N)
    cnt = v.count(5)                            # Count occurrences — O(N)
    v.clear()                                   # Empty list in-place

    # List Comprehensions
    squares = [x * x for x in range(10) if x % 2 == 0]
    flat = [val for row in grid for val in row] # Flatten 2D -> 1D (outer loop first, then inner)
```

> ### Tuples (Immutable Sequences & Hashable Keys)

```python
def tuples_demo():
    p = (10, "ten")
    single = (42,)                              # Trailing comma REQUIRED for 1-element tuple!
    x, label = p                                # Unpack

    # Tuples compare lexicographically (element-by-element): (1, 5) < (2, 0)
    # Because tuples of immutables are HASHABLE, use them as dict keys or set elements!
    visited = {(0, 0), (1, 2)}                  # Grid coordinates in BFS/DFS
    visited.add((2, 3))

    # Classic Group Anagrams key: 26-char frequency tuple -> O(K) hash key!
    word = "eat"
    freq = [0] * 26
    for ch in word:
        freq[ord(ch) - ord("a")] += 1
    key = tuple(freq)                           # Hashable! Lists cannot be dict/set keys.
```

> ### Dictionaries (Hash Maps — Insertion-Ordered in Python 3.7+)

```python
def dicts_demo():
    mp = {"apple": 3, "banana": 5}
    squares_mp = {x: x * x for x in range(5)}   # Dict comprehension

    mp["cherry"] = 10                           # Insert / overwrite — O(1) avg
    val = mp.get("mango", 0)                    # Safe lookup: returns 0 instead of KeyError!

    # Insert default ONLY if key is missing, and return its value (great for building graphs)
    adj = {}
    adj.setdefault(1, []).append(2)             # adj is {1: [2]}

    if "apple" in mp:                           # Membership check on KEYS — O(1) avg
        removed_val = mp.pop("apple")           # Remove & return value
    mp.pop("missing", None)                     # Safe delete without KeyError
    # del mp["banana"]                          # Delete key directly

    # Iteration (preserves insertion order!)
    for k in mp:                                # Iterate keys
        pass
    for v in mp.values():                       # Iterate values
        pass
    for k, v in mp.items():                     # Iterate (key, value) pairs
        pass

    # Merge dictionaries (Python 3.9+)
    merged = mp | {"date": 7, "banana": 99}     # Right side wins on key collisions
    mp |= {"fig": 2}                            # In-place update (same as mp.update(...))
```

> ### Sets & Frozensets (Hash Sets)

```python
def sets_demo():
    s = set()                                   # IMPORTANT: {} creates an empty DICT, not an empty set!
    s = {1, 2, 3}
    s.add(4)                                    # Insert — O(1) avg
    s.update([5, 6])                            # Insert multiple elements

    s.remove(4)                                 # Remove — raises KeyError if missing!
    s.discard(999)                              # Safe remove — NO error if missing!
    elem = s.pop()                              # Remove & return an arbitrary element

    exists = 2 in s                             # O(1) average lookup

    # Set Algebra
    a, b = {1, 2, 3, 4}, {3, 4, 5, 6}
    uni  = a | b                                # Union: {1, 2, 3, 4, 5, 6}
    inter = a & b                               # Intersection: {3, 4}
    diff = a - b                                # Difference: {1, 2}
    sym  = a ^ b                                # Symmetric difference: {1, 2, 5, 6}
    is_sub = {1, 2} <= a                        # Subset check (True); '<' for proper subset

    # Immutable & hashable set (can be stored inside another set or used as DP state key)
    fs = frozenset([1, 2, 3])
```

---

## Collections, Heaps & Binary Search

> ### `collections` (`deque`, `defaultdict`, `Counter`, `OrderedDict`)

```python
from collections import deque, defaultdict, Counter, OrderedDict, namedtuple

def collections_demo():
    # 1. DEQUE: O(1) push/pop at BOTH ends (Use for BFS, 0-1 BFS, Monotonic Queues!)
    dq = deque([1, 2, 3])
    dq.append(4)                                # Push back — O(1)
    dq.appendleft(0)                            # Push front — O(1)
    right = dq.pop()                            # Pop back — O(1)
    left = dq.popleft()                         # Pop front — O(1)
    dq.rotate(1)                                # Rotate right by 1 (negative rotates left)
    window = deque(maxlen=3)                    # Auto-evicts oldest item when full

    # 2. DEFAULTDICT: Auto-initializes missing keys via factory function
    freq = defaultdict(int)                     # Default 0
    freq["a"] += 1

    graph = defaultdict(list)                   # Default [] (cleanest adjacency list!)
    graph[0].append(1)

    dist = defaultdict(lambda: float("inf"))    # Default +inf (cleanest for Dijkstra!)

    # 3. COUNTER: Frequency Hash Map / Multiset
    cnt = Counter([1, 1, 2, 3, 3, 3])           # Counter({3: 3, 1: 2, 2: 1})
    s_cnt = Counter("mississippi")
    top2 = s_cnt.most_common(2)                 # [('i', 4), ('s', 4)] — O(N log K)
    print(s_cnt["z"])                           # Missing keys return 0 (does NOT insert 'z'!)
    total = s_cnt.total()                       # Sum of all counts (Python 3.10+)

    # Multiset arithmetic (drops <= 0 counts automatically!)
    c1, c2 = Counter("aabbc"), Counter("abc")
    diff = c1 - c2                              # Counter({'a': 1, 'b': 1})
    subseq_ok = c2 <= c1                        # Multiset containment check (Python 3.10+)!

    # 4. ORDEREDDICT: Doubly-linked hash map -> O(1) LRU Cache in 10 lines!
    lru = OrderedDict()
    lru["k1"] = 100
    lru["k2"] = 200
    lru.move_to_end("k1")                       # Mark 'k1' as most-recently used — O(1)
    oldest_k, oldest_v = lru.popitem(last=False)# Evict least-recently used (front) — O(1)

    # 5. NAMEDTUPLE: Lightweight readable tuple
    Edge = namedtuple("Edge", ["u", "v", "w"])
    e = Edge(0, 1, 15)                          # e.u, e.v, e.w
```

> ### Heaps / Priority Queues (`heapq` — Min-Heap)

```python
import heapq

# Wrapper when custom comparator or non-comparable objects are pushed to heap
class MaxItem:
    def __init__(self, val):
        self.val = val
    def __lt__(self, other):
        return self.val > other.val             # Invert '<' for Max-Heap

def heaps_demo():
    # 1. Min-Heap (Python ONLY has min-heap built-in!)
    pq = []
    heapq.heappush(pq, 5)                       # O(log N)
    heapq.heappush(pq, 1)
    heapq.heappush(pq, 3)

    smallest = pq[0]                            # Peek min WITHOUT popping — O(1)
    popped = heapq.heappop(pq)                  # Pop min (1) — O(log N)

    # Build heap in-place from an existing list in O(N) time!
    nums = [9, 4, 7, 1, 3]
    heapq.heapify(nums)

    # Combined push+pop in a single O(log N) step (faster than push then pop):
    val = heapq.heappushpop(nums, 2)            # Push 2, then pop min (great for Top-K!)
    val2 = heapq.heapreplace(nums, 10)          # Pop min first, then push 10

    # 2. Max-Heap Trick: Negate numeric priorities!
    max_pq = []
    for x in [3, 1, 5]:
        heapq.heappush(max_pq, -x)
    largest = -heapq.heappop(max_pq)            # 5

    # 3. Tuple Priorities & Tie-Breaking (e.g., Dijkstra: (dist, tie_id, node_obj))
    # Including a unique integer 'tie_id' prevents Python from comparing non-comparable objects on ties!
    dijkstra_pq = [(0, 0, "start_node")]

    # 4. Top-K & K-Way Sorted Stream Merge
    top3 = heapq.nlargest(3, [5, 1, 8, 3, 9])   # [9, 8, 5] — O(N log K)
    bot2 = heapq.nsmallest(2, ["pear", "fig", "apple"], key=len)
    merged_iter = heapq.merge([1, 4, 7], [2, 5, 6])  # Lazy O(N log K) iterator over sorted lists
```

> ### Binary Search (`bisect`) & Balanced BSTs (`SortedList`)

```python
import bisect
from sortedcontainers import SortedList, SortedDict, SortedSet  # Pre-installed on LeetCode!

def search_and_ordered():
    arr = [1, 3, 3, 3, 5, 8]                    # MUST be sorted!

    # bisect_left  == C++ std::lower_bound (first index i where arr[i] >= x)
    lb = bisect.bisect_left(arr, 3)             # 1

    # bisect_right == C++ std::upper_bound (first index i where arr[i] > x)
    ub = bisect.bisect_right(arr, 3)            # 4  (alias: bisect.bisect(arr, 3))

    count_of_3 = ub - lb                        # 3 — frequency in O(log N)
    exists = lb < len(arr) and arr[lb] == 3     # Binary search existence check

    # Greatest element < x:  arr[bisect_left(arr, x) - 1]  (if index > 0)
    # Greatest element <= x: arr[bisect_right(arr, x) - 1] (if index > 0)

    # Custom key in bisect (Python 3.10+)
    pairs = [(1, "a"), (4, "b"), (7, "c")]
    idx = bisect.bisect_left(pairs, 4, key=lambda p: p[0])  # 1

    # Insert while keeping sorted (search is O(log N), list shift is O(N))
    bisect.insort_left(arr, 4)

    # SortedList: C++ multiset + PBDS ordered_set in Python! All ops O(log N)!
    sl = SortedList([10, 30, 20, 20])           # SortedList([10, 20, 20, 30])
    sl.add(25)                                  # O(log N)
    sl.discard(20)                              # Removes ONE occurrence of 20 — O(log N)
    smallest, largest = sl[0], sl[-1]           # O(1) / O(log N) random access by index!
    kth = sl[2]                                 # PBDS find_by_order(2) -> 25
    rank = sl.bisect_left(25)                   # PBDS order_of_key(25) -> count strictly < 25
```

---

## Sorting, Memoization & Combinatorics

> ### Sorting & Custom Comparators

```python
from functools import cmp_to_key

def sorting_demo():
    nums = [4, 1, 5, 2]
    sorted_copy = sorted(nums)                  # Returns NEW list — works on ANY iterable (Timsort, O(N log N), stable!)
    nums.sort(reverse=True)                     # Sorts list IN-PLACE (returns None!)

    # Multi-criteria key: sort intervals by end ASC, then start DESC
    intervals = [[1, 4], [2, 4], [1, 2]]
    intervals.sort(key=lambda x: (x[1], -x[0])) # [[1, 2], [2, 4], [1, 4]]

    # Custom pairwise comparator via cmp_to_key (e.g., Largest Number string concat)
    # Return < 0 if a comes BEFORE b, > 0 if AFTER, 0 if equal
    strs = ["3", "30", "34", "5", "9"]
    def compare(a: str, b: str) -> int:
        if a + b > b + a:
            return -1
        return 1 if a + b < b + a else 0

    strs.sort(key=cmp_to_key(compare))          # ['9', '5', '34', '3', '30']
```

> ### Top-Down DP (`@cache`) & `itertools`

```python
from functools import cache, lru_cache, reduce
import itertools
import operator

def functional_and_itertools():
    # 1. Instant Memoization for Top-Down DP (arguments MUST be hashable: int, str, tuple, frozenset)
    @cache                                      # Equivalent to @lru_cache(maxsize=None) (Python 3.9+)
    def dfs(i: int, rem: int) -> int:
        if rem == 0:
            return 1
        if i < 0 or rem < 0:
            return 0
        return dfs(i - 1, rem) + dfs(i - 1, rem - 1)

    ans = dfs(10, 3)
    dfs.cache_clear()                           # Tip: Clear cache at end on LeetCode to prevent MLE across test cases!

    # 2. Prefix Sums / Prefix Max (`itertools.accumulate`)
    arr = [3, 1, 4, 2]
    pref_sum = list(itertools.accumulate(arr, initial=0))    # [0, 3, 4, 8, 10]
    pref_max = list(itertools.accumulate(arr, max))          # [3, 3, 4, 4]
    xor_all  = reduce(operator.xor, arr, 0)                  # XOR of entire array

    # 3. Combinatorics & Iteration Helpers
    perms = list(itertools.permutations([1, 2, 3], r=2))     # Ordered r-tuples
    combs = list(itertools.combinations([1, 2, 3], r=2))     # Unordered r-subsets [(1,2), (1,3), (2,3)]
    cart  = list(itertools.product([0, 1], repeat=3))        # All 2^3 binary tuples

    # Run-Length Encoding in one line with groupby!
    rle = [(ch, sum(1 for _ in grp)) for ch, grp in itertools.groupby("aaabbc")] # [('a', 3), ('b', 2), ('c', 1)]

    # Consecutive sliding pairs (Python 3.10+) & Chaining iterables
    adj_pairs = list(itertools.pairwise([10, 20, 30, 40]))   # [(10, 20), (20, 30), (30, 40)]
    chained = list(itertools.chain([1, 2], [3, 4]))          # [1, 2, 3, 4]
```

---

## Strings, Regex, Math & Bit Manipulation

> ### Strings & Character Operations

```python
import string
import re

def strings_and_regex():
    # Strings are IMMUTABLE! Never build strings via `s += ch` in large loops; collect in a list & join in O(N)!
    buf = []
    for ch in "hello":
        buf.append(ch.upper())
    res = "".join(buf)                          # "HELLO" — O(N)

    s = "  hello, world!  "
    print(s.strip(), s.lstrip(), s.rstrip())    # Trim whitespace (or s.strip(".,!"))
    words = "a   b\tc".split()                  # Split on arbitrary whitespace -> ['a', 'b', 'c']
    csv_parts = "a,b,,c".split(",")             # Exact delimiter -> ['a', 'b', '', 'c']

    s2 = "banana"
    print(s2.find("na"))                        # 2 (-1 if NOT found; .index() raises ValueError!)
    print(s2.rfind("na"))                       # 4 (search from right)
    print(s2.count("na"))                       # 2 (non-overlapping occurrences)
    print(s2.replace("na", "XY", 1))            # "baXYna" (optional max replacements)
    print(s2.startswith("ba"), s2.endswith("na"))

    # Character checks & ASCII conversions
    ch = "7"
    ch.isalnum(); ch.isalpha(); ch.isdigit(); ch.islower(); ch.isupper(); ch.isspace()
    idx = ord("d") - ord("a")                   # 3
    letter = chr(ord("a") + 3)                  # 'd'
    alphabet = string.ascii_lowercase           # 'abcdefghijklmnopqrstuvwxyz'

    # Number <-> String & Base Formatting
    n = int("1011", 2)                          # Binary -> 11 (base 16: int("ff", 16))
    b_str = bin(11)[2:]                         # '1011' (or f"{11:b}", zero-padded f"{11:08b}")
    formatted = f"{3.1415926:.3f}"              # '3.142'

    # Regular Expressions (re)
    ints = list(map(int, re.findall(r"-?\d+", "x=-12, y=35, z=0")))  # [-12, 35, 0]
    cleaned = re.sub(r"[^a-z0-9]", "", "A man, a plan!".lower())     # "amanaplan"
    tokens = re.split(r"[,;\s]+", "one, two;three  four")            # ['one', 'two', 'three', 'four']
```

> ### Math, Bitwise Tricks & Random

```python
import math
import random

def math_bits_random():
    # Exact Integer Math (NO float precision loss even for 10^18!)
    g = math.gcd(12, 18, 30)                    # 6 (accepts >= 2 args in Python 3.9+)
    l = math.lcm(12, 18)                        # 36
    root = math.isqrt(10**30)                   # Exact floor(sqrt(n)) as int!
    ways = math.comb(50, 5)                     # Exact nCr
    arr_ways = math.perm(10, 3)                 # Exact nPr
    fact = math.factorial(20)

    # Bit Manipulation
    x = 40                                      # 0b101000
    ones = x.bit_count()                        # Popcount (set bits) -> 2 (Python 3.10+, C-speed!)
    msb_len = x.bit_length()                    # Bits needed -> 6 (highest set bit index = bit_length() - 1)
    lowbit = x & -x                             # Isolate lowest set bit -> 8 (Fenwick / BIT!)
    clear_low = x & (x - 1)                     # Clear lowest set bit -> 32
    is_pow2 = x > 0 and (x & (x - 1)) == 0

    # IMPORTANT: Python ints have infinite sign extension (~0 == -1)!
    # For 32-bit signed bitwise problems (LeetCode), mask with 0xFFFFFFFF:
    MASK32 = 0xFFFFFFFF
    u32 = (-5) & MASK32                         # Unsigned 32-bit representation
    signed32 = u32 if u32 <= 0x7FFFFFFF else u32 - (1 << 32)

    # Random (Crucial for QuickSelect / Treaps / Monte Carlo)
    random.seed(42)
    r_int = random.randint(0, 10)               # Inclusive [0, 10]
    pick = random.choice([10, 20, 30])
    k_sample = random.sample(range(100), k=5)   # Without replacement
    arr = [1, 2, 3, 4]
    random.shuffle(arr)                         # In-place Fisher-Yates shuffle
```

---

## Classes, Closures & Quick DSA Templates

```python
from dataclasses import dataclass

@dataclass(order=True, frozen=True)             # Auto-generates __init__, __repr__, __eq__, __lt__, __hash__!
class State:
    cost: int
    node: int

# Compact Disjoint Set Union (Union-Find) + Dict-based Trie + nonlocal DFS
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.size = [1] * n
        self.components = n

    def find(self, x: int) -> int:
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]  # Path halving
            x = self.parent[x]
        return x

    def union(self, a: int, b: int) -> bool:
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        if self.size[ra] < self.size[rb]:
            ra, rb = rb, ra
        self.parent[rb] = ra
        self.size[ra] += self.size[rb]
        self.components -= 1
        return True

def dsa_idioms(n: int, adj: list[list[int]], words: list[str]):
    # 1. Nested DFS mutating outer scalar with `nonlocal` (avoids self.ans boilerplate!)
    best_diameter = 0
    def dfs(u: int, parent: int) -> int:
        nonlocal best_diameter
        top1 = top2 = 0
        for v in adj[u]:
            if v != parent:
                d = 1 + dfs(v, u)
                if d > top1:
                    top1, top2 = d, top1
                elif d > top2:
                    top2 = d
        best_diameter = max(best_diameter, top1 + top2)
        return top1
    dfs(0, -1)

    # 2. Concise Dictionary Trie (faster & shorter than custom TrieNode classes in Python!)
    trie = {}
    for w in words:
        cur = trie
        for ch in w:
            cur = cur.setdefault(ch, {})
        cur["#"] = True                         # End-of-word marker
```

---

## NumPy (Vectorization & Linear Algebra for ML)

### Creation, Indexing & Broadcasting

> ### Array Creation, Dtypes & Random

```python
import numpy as np

def numpy_creation():
    x = np.array([[1.0, 2.0], [3.0, 4.0]], dtype=np.float32)
    print(x.shape, x.ndim, x.size, x.dtype)     # (2, 2), 2, 4, float32

    zeros = np.zeros((3, 4), dtype=np.float32)
    ones  = np.ones((3, 4), dtype=np.int64)
    full  = np.full((2, 3), fill_value=-1.0)
    eye   = np.eye(4)                           # 4x4 Identity matrix
    z_like = np.zeros_like(x)                   # Same shape & dtype as x

    seq   = np.arange(0, 10, 2)                 # [0, 2, 4, 6, 8]
    grid  = np.linspace(0.0, 1.0, num=5)        # [0., 0.25, 0.5, 0.75, 1.] (inclusive!)
    casted = x.astype(np.float64)

    # Modern NumPy Random Generator (preferred over legacy np.random.seed)
    rng = np.random.default_rng(seed=42)
    w = rng.normal(loc=0.0, scale=0.02, size=(128, 64))
    u = rng.uniform(0.0, 1.0, size=(32,))
    idx = rng.permutation(100)                  # Shuffled indices [0..99] for mini-batching!
    sampled = rng.choice(100, size=16, replace=False)
```

> ### Indexing, Masking, Reshaping & Stacking

```python
def numpy_manipulation():
    X = np.arange(12, dtype=np.float32).reshape(3, 4)

    # Slicing (returns a VIEW sharing memory — use .copy() if independent copy needed!)
    col0 = X[:, 0]                              # Shape (3,)
    last_col = X[:, -1:]                        # Shape (3, 1) — slice preserves 2D rank!
    sub = X[:2, 1:3]                            # Top-left 2x2 slice

    # Boolean Masking & Conditional Selection
    pos_vals = X[X > 5]                         # 1D array of matching elements
    relu_X = np.where(X > 0, X, 0.0)            # Vectorized if-else (or np.maximum(X, 0.0))
    clipped = np.clip(X, a_min=2.0, a_max=9.0)

    # Argmax, Argsort & Fast Top-K (argpartition is O(N) vs O(N log N) sort!)
    best_cls = np.argmax(X, axis=-1)            # Index of max per row -> shape (3,)
    order = np.argsort(X, axis=-1)              # Sorted indices ascending
    topk_idx = np.argpartition(X, -2, axis=-1)[:, -2:]  # Top-2 indices per row (unsorted)

    # Reshaping & Axis Manipulation
    flat_view = X.ravel()                       # 1D view if contiguous (.flatten() always copies)
    col_vec = col0[:, None]                     # Add axis -> (3, 1) (same as np.expand_dims(col0, axis=1))
    row_vec = col0[None, :]                     # Add axis -> (1, 3)
    squeezed = np.squeeze(col_vec, axis=-1)     # Remove size-1 axis -> (3,)
    X_T = X.T                                   # 2D transpose; for N-D use X.transpose(0, 2, 1)

    # Concatenation & Stacking
    cat_rows = np.concatenate([X, X], axis=0)   # (6, 4) — joins along EXISTING axis
    stacked  = np.stack([X, X], axis=0)         # (2, 3, 4) — creates NEW axis!
```

> ### Broadcasting, Aggregations & Linear Algebra

```python
def numpy_linalg_and_math():
    X = np.random.randn(64, 16)                 # (batch=64, features=16)

    # ALWAYS pay attention to `axis` and `keepdims=True` for safe broadcasting!
    # Standardize features (zero mean, unit variance per column):
    mean = X.mean(axis=0, keepdims=True)        # (1, 16)
    std  = X.std(axis=0, keepdims=True) + 1e-8  # (1, 16)
    X_norm = (X - mean) / std                   # Broadcasts cleanly -> (64, 16)

    # Numerically Stable Row-wise Softmax (subtract row max to prevent exp overflow!)
    logits = np.random.randn(64, 10)
    shifted = logits - logits.max(axis=-1, keepdims=True)
    exp_z = np.exp(shifted)
    probs = exp_z / exp_z.sum(axis=-1, keepdims=True)

    # Classic ML Trick: Pairwise Squared L2 Distance Matrix between A (N, D) and B (M, D)
    # ||a - b||^2 = ||a||^2 + ||b||^2 - 2 <a, b>  (Avoids huge (N, M, D) intermediate tensor!)
    A, B = np.random.randn(100, 16), np.random.randn(25, 16)
    sq_dists = (
        np.sum(A ** 2, axis=1, keepdims=True)   # (100, 1)
        + np.sum(B ** 2, axis=1)[None, :]       # (1, 25)
        - 2.0 * (A @ B.T)                       # (100, 25)
    )
    dists = np.sqrt(np.maximum(sq_dists, 0.0))  # Clamp tiny negative float noise

    # Matrix Multiplication, Einsum & Solvers
    W = np.random.randn(16, 8)
    out = X @ W                                 # Matrix multiply (64, 8) (same as np.matmul)
    batched = np.einsum("bqd,bkd->bqk", np.ones((4, 10, 16)), np.ones((4, 12, 16))) # Attention scores!

    l2_norms = np.linalg.norm(X, ord=2, axis=-1, keepdims=True)
    # Solve Ax = b directly (faster & much more stable than np.linalg.inv(M) @ rhs!)
    M = X.T @ X + 1e-3 * np.eye(16)
    rhs = np.random.randn(16)
    weights = np.linalg.solve(M, rhs)

    # Eigendecomposition (symmetric -> eigh, used in PCA!) & SVD
    eigvals, eigvecs = np.linalg.eigh(M)        # Ascending eigenvalues
    U, S, Vt = np.linalg.svd(X, full_matrices=False)
```

---

## Pandas (Data Wrangling & Feature Engineering)

> ### I/O, Inspection & Filtering

```python
import pandas as pd
import numpy as np

def pandas_basics():
    # Creation & I/O
    df = pd.DataFrame({
        "user_id": [1, 2, 1, 3, 2],
        "city": ["NY", "SF", "NY", "LA", None],
        "spend": [120.0, 250.5, 80.0, np.nan, 310.0],
        "ts": pd.to_datetime(["2026-01-01", "2026-01-02", "2026-01-05", "2026-01-06", "2026-01-09"]),
    })
    # df = pd.read_csv("train.csv")             # Also read_parquet("data.parquet"), read_json(...)
    # df.to_parquet("clean.parquet", index=False)

    # Quick EDA Inspection
    df.head(5); df.info(); df.describe()
    null_counts = df.isna().sum()               # Missing count per column
    city_dist = df["city"].value_counts(dropna=False, normalize=True)
    unique_users = df["user_id"].nunique()

    # Selection: .loc (LABEL / boolean mask) vs .iloc (INTEGER position)
    high_ny = df.loc[(df["city"] == "NY") & (df["spend"] > 100), ["user_id", "spend"]]
    first_two = df.iloc[:2, :3]                 # Rows 0..1, cols 0..2
    filtered = df[df["city"].isin(["NY", "SF"]) & df["spend"].between(50, 300)]
```

> ### Cleaning, GroupBy, Joins & Window Features

```python
def pandas_wrangling(df: pd.DataFrame):
    # Missing Value Imputation & Deduplication
    df = df.copy()
    df["spend"] = df["spend"].fillna(df["spend"].median())
    df["city"] = df["city"].fillna("UNKNOWN")
    df = df.drop_duplicates(subset=["user_id", "ts"], keep="last")

    # Vectorized Feature Engineering (prefer vectorized ops / np.select over slow row-wise .apply!)
    df["log_spend"] = np.log1p(df["spend"])     # log(1 + x) safe for zeros!
    df["tier"] = np.select(
        [df["spend"] >= 250, df["spend"] >= 100],
        ["gold", "silver"],
        default="bronze",
    )
    df["dow"] = df["ts"].dt.dayofweek           # Datetime accessor (.dt.year, .dt.month, .dt.hour)
    ohe_df = pd.get_dummies(df, columns=["city"], drop_first=True, dtype=int)

    # Named GroupBy Aggregations
    user_stats = (
        df.groupby("user_id", as_index=False)
        .agg(
            total_spend=("spend", "sum"),
            avg_spend=("spend", "mean"),
            tx_count=("spend", "count"),
        )
    )

    # Group-wise Transform (keeps original row count — essential for group-mean normalization!)
    df["user_avg"] = df.groupby("user_id")["spend"].transform("mean")
    df["spend_vs_avg"] = df["spend"] - df["user_avg"]

    # Time-Series Lag & Rolling Window Features (sort by time first!)
    df = df.sort_values(["user_id", "ts"])
    df["prev_spend"] = df.groupby("user_id")["spend"].shift(1)
    df["rolling_2_mean"] = (
        df.groupby("user_id")["spend"]
        .transform(lambda s: s.rolling(window=2, min_periods=1).mean())
    )

    # Relational Joins (SQL LEFT / INNER JOIN) & Sorting
    merged = pd.merge(df, user_stats, on="user_id", how="left")
    merged = merged.sort_values(by=["total_spend", "ts"], ascending=[False, True])
```

---

## Scikit-Learn (Classical ML Pipelines & Evaluation)

```python
import numpy as np
from sklearn.model_selection import train_test_split, StratifiedKFold, cross_val_score, GridSearchCV
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.linear_model import LogisticRegression, Ridge
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.decomposition import PCA
from sklearn.cluster import KMeans
from sklearn.metrics import (
    accuracy_score, f1_score, roc_auc_score, average_precision_score,
    classification_report, confusion_matrix, root_mean_squared_error, r2_score,
)

def sklearn_pipeline_demo(df, num_cols: list[str], cat_cols: list[str], target_col: str):
    X = df[num_cols + cat_cols]
    y = df[target_col].to_numpy()

    # 1. Stratified Split (preserves class balance in train & test!)
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, stratify=y, random_state=42
    )

    # 2. Leakage-Free Preprocessing + Model Pipeline
    # NEVER fit scalers/imputers on X_test! Pipeline automatically fits ONLY on training folds.
    num_pipe = Pipeline([
        ("imputer", SimpleImputer(strategy="median")),
        ("scaler", StandardScaler()),
    ])
    cat_pipe = Pipeline([
        ("imputer", SimpleImputer(strategy="most_frequent")),
        ("ohe", OneHotEncoder(handle_unknown="ignore", sparse_output=False)),
    ])
    preprocessor = ColumnTransformer([
        ("num", num_pipe, num_cols),
        ("cat", cat_pipe, cat_cols),
    ])

    clf = Pipeline([
        ("prep", preprocessor),
        ("model", LogisticRegression(C=1.0, max_iter=1000, class_weight="balanced")),
    ])

    # 3. Cross-Validation & Hyperparameter Tuning
    cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
    cv_auc = cross_val_score(clf, X_train, y_train, cv=cv, scoring="roc_auc", n_jobs=-1)

    grid = GridSearchCV(
        clf,
        param_grid={"model__C": [0.1, 1.0, 10.0]},
        cv=cv,
        scoring="roc_auc",
        n_jobs=-1,
    )
    grid.fit(X_train, y_train)
    best_model = grid.best_estimator_

    # 4. Predictions & Evaluation Metrics
    y_pred = best_model.predict(X_test)
    y_prob = best_model.predict_proba(X_test)[:, 1]   # Positive-class probabilities!

    acc    = accuracy_score(y_test, y_pred)
    f1     = f1_score(y_test, y_pred)                 # Use average="macro" for multiclass
    roc    = roc_auc_score(y_test, y_prob)            # Pass PROBABILITIES/scores, NOT hard labels!
    pr_auc = average_precision_score(y_test, y_prob)  # Better than ROC-AUC under heavy class imbalance!
    cm     = confusion_matrix(y_test, y_pred)
    print(classification_report(y_test, y_pred))

    # Regression metrics quick ref:
    # rmse = root_mean_squared_error(y_true, y_hat)
    # r2   = r2_score(y_true, y_hat)

    # Unsupervised quick ref:
    # X_pca = PCA(n_components=0.95).fit_transform(X_scaled)   # Keep 95% variance
    # labels = KMeans(n_clusters=5, n_init="auto", random_state=42).fit_predict(X_scaled)
```

---

## PyTorch (Deep Learning, Autograd & Training Loops)

### Tensors, Autograd & Data Loading

> ### Tensors, Shapes, Devices & Autograd

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import Dataset, DataLoader

def pytorch_tensors_and_autograd():
    # Device-agnostic setup
    device = torch.device(
        "cuda" if torch.cuda.is_available()
        else "mps" if torch.backends.mps.is_available()
        else "cpu"
    )
    torch.manual_seed(42)

    # Creation & NumPy zero-copy bridge (on CPU)
    x = torch.randn(4, 8, 16, dtype=torch.float32, device=device)  # (B, T, D)
    zeros = torch.zeros_like(x)
    idx = torch.arange(8, device=device)

    # Reshaping: .reshape() handles non-contiguous tensors safely; .view() requires .contiguous()
    flat = x.reshape(4, -1)                     # (4, 128)
    swapped = x.transpose(1, 2)                 # Swap dims 1 & 2 -> (4, 16, 8)
    permuted = x.permute(2, 0, 1).contiguous()  # Arbitrary dim order -> (16, 4, 8)
    unsq = x.unsqueeze(1)                       # Insert size-1 dim -> (4, 1, 8, 16)
    sq = unsq.squeeze(1)                        # Remove size-1 dim -> (4, 8, 16)

    cat_t = torch.cat([x, x], dim=1)            # (4, 16, 16)
    stk_t = torch.stack([x, x], dim=0)          # (2, 4, 8, 16)

    # Autograd Mechanics
    w = torch.randn(16, 1, device=device, requires_grad=True)
    out = (x @ w).mean()
    out.backward()                              # Computes d(out)/dw into w.grad
    grad_norm = w.grad.norm().item()            # .item() extracts Python float (no graph leak!)
    detached = out.detach().cpu().numpy()       # Detach from graph -> move to CPU -> NumPy

    # Disable gradient tracking during evaluation / inference (saves VRAM & compute!)
    with torch.inference_mode():                # Faster modern replacement for torch.no_grad()
        pred = x @ w
```

> ### `Dataset`, `DataLoader`, `nn.Module` & Complete Training Loop

```python
class TabularDataset(Dataset):
    def __init__(self, features: torch.Tensor, labels: torch.Tensor):
        self.X = features
        self.y = labels

    def __len__(self) -> int:
        return len(self.X)

    def __getitem__(self, idx: int):
        return self.X[idx], self.y[idx]

class MLPClassifier(nn.Module):
    def __init__(self, in_dim: int, hidden_dim: int, num_classes: int, dropout: float = 0.1):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(in_dim, hidden_dim),
            nn.LayerNorm(hidden_dim),
            nn.GELU(),
            nn.Dropout(dropout),
            nn.Linear(hidden_dim, num_classes), # Output RAW LOGITS (no Softmax before CrossEntropyLoss!)
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.net(x)

def train_pytorch_model(train_ds: Dataset, val_ds: Dataset, in_dim: int, num_classes: int):
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    use_amp = device.type == "cuda"

    train_loader = DataLoader(train_ds, batch_size=64, shuffle=True, pin_memory=use_amp)
    val_loader   = DataLoader(val_ds, batch_size=128, shuffle=False, pin_memory=use_amp)

    model = MLPClassifier(in_dim, hidden_dim=256, num_classes=num_classes).to(device)
    criterion = nn.CrossEntropyLoss()           # Expects raw logits (B, C) & int64 targets (B,)!
    # Binary classification: use nn.BCEWithLogitsLoss() with raw logits (B,) & float targets (B,)
    optimizer = torch.optim.AdamW(model.parameters(), lr=3e-4, weight_decay=1e-2)
    scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=10)

    for epoch in range(10):
        # ── TRAIN ──
        model.train()                           # Enables Dropout & BatchNorm updates!
        train_loss = 0.0
        for xb, yb in train_loader:
            xb, yb = xb.to(device, non_blocking=True), yb.to(device, non_blocking=True)

            optimizer.zero_grad(set_to_none=True)
            with torch.autocast(device_type=device.type, dtype=torch.bfloat16, enabled=use_amp):
                logits = model(xb)
                loss = criterion(logits, yb)

            loss.backward()
            torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
            optimizer.step()
            train_loss += loss.item() * xb.size(0)

        scheduler.step()

        # ── EVALUATE ──
        model.eval()                            # Disables Dropout & freezes BatchNorm stats!
        correct = total = 0
        with torch.inference_mode():
            for xb, yb in val_loader:
                xb, yb = xb.to(device), yb.to(device)
                preds = model(xb).argmax(dim=-1)
                correct += (preds == yb).sum().item()
                total += yb.size(0)

    # Save & Load Checkpoint (always save state_dict, not pickled model object!)
    torch.save(model.state_dict(), "model_weights.pt")
    model.load_state_dict(torch.load("model_weights.pt", map_location=device, weights_only=True))
```

---

## ML / AI Coding Interview Implementations

> ### Logistic Regression & K-Means From Scratch (NumPy)

```python
import numpy as np

def fit_logistic_regression(X: np.ndarray, y: np.ndarray, lr: float = 0.1, steps: int = 500, l2: float = 1e-4):
    """Binary Logistic Regression via Vectorized Gradient Descent. X: (N, D), y: (N,) in {0, 1}."""
    n, d = X.shape
    w = np.zeros(d, dtype=np.float64)
    b = 0.0

    for _ in range(steps):
        z = X @ w + b
        # Numerically stable sigmoid: clip or branch to avoid exp(-z) overflow
        p = 1.0 / (1.0 + np.exp(-np.clip(z, -250.0, 250.0)))
        err = p - y                             # (N,) — derivative of BCE wrt logits z!
        dw = (X.T @ err) / n + l2 * w           # (D,)
        db = float(np.mean(err))
        w -= lr * dw
        b -= lr * db

    return w, b

def kmeans_numpy(X: np.ndarray, k: int, max_iters: int = 100, seed: int = 42):
    """Vectorized K-Means Clustering. X: (N, D) -> returns (centroids (K, D), labels (N,))."""
    rng = np.random.default_rng(seed)
    centroids = X[rng.choice(len(X), size=k, replace=False)].copy()
    labels = np.zeros(len(X), dtype=np.int64)

    for _ in range(max_iters):
        # 1. Assign step: pairwise squared L2 distances (N, K)
        dists = (
            np.sum(X ** 2, axis=1, keepdims=True)
            + np.sum(centroids ** 2, axis=1)[None, :]
            - 2.0 * (X @ centroids.T)
        )
        new_labels = np.argmin(dists, axis=1)
        if np.array_equal(new_labels, labels):
            break
        labels = new_labels

        # 2. Update step: recompute cluster means (handle empty clusters safely)
        for c in range(k):
            mask = labels == c
            if np.any(mask):
                centroids[c] = X[mask].mean(axis=0)
            else:
                centroids[c] = X[rng.integers(len(X))]

    return centroids, labels
```

> ### Causal Multi-Head Self-Attention From Scratch (PyTorch)

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F

class CausalSelfAttention(nn.Module):
    """Standard Transformer Decoder Causal Multi-Head Self-Attention. Input/Output: (B, T, C)."""
    def __init__(self, d_model: int, n_heads: int, dropout: float = 0.0):
        super().__init__()
        assert d_model % n_heads == 0
        self.n_heads = n_heads
        self.head_dim = d_model // n_heads
        self.qkv_proj = nn.Linear(d_model, 3 * d_model, bias=False)
        self.out_proj = nn.Linear(d_model, d_model, bias=False)
        self.attn_drop = nn.Dropout(dropout)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        B, T, C = x.shape
        q, k, v = self.qkv_proj(x).chunk(3, dim=-1)

        # Reshape (B, T, C) -> (B, n_heads, T, head_dim)
        q = q.view(B, T, self.n_heads, self.head_dim).transpose(1, 2)
        k = k.view(B, T, self.n_heads, self.head_dim).transpose(1, 2)
        v = v.view(B, T, self.n_heads, self.head_dim).transpose(1, 2)

        # Scaled dot-product scores: (B, n_heads, T, T)
        scores = (q @ k.transpose(-2, -1)) / math.sqrt(self.head_dim)

        # Apply upper-triangular causal mask so token t only attends to <= t
        causal_mask = torch.triu(torch.ones(T, T, device=x.device, dtype=torch.bool), diagonal=1)
        scores = scores.masked_fill(causal_mask, float("-inf"))

        attn = self.attn_drop(F.softmax(scores, dim=-1))
        out = (attn @ v).transpose(1, 2).contiguous().view(B, T, C)
        # Note: In production PyTorch 2+, replace manual scores/mask/softmax with FlashAttention:
        # out = F.scaled_dot_product_attention(q, k, v, is_causal=True)
        return self.out_proj(out)
```

---

## Visualization (`matplotlib`) & Quick Reference

```python
import matplotlib.pyplot as plt

def plot_training_curves(train_losses: list[float], val_losses: list[float]):
    fig, ax = plt.subplots(figsize=(7, 4), dpi=120)
    ax.plot(train_losses, label="Train Loss", linewidth=2)
    ax.plot(val_losses, label="Val Loss", linestyle="--", linewidth=2)
    ax.set_title("Training & Validation Loss")
    ax.set_xlabel("Epoch")
    ax.set_ylabel("Loss")
    ax.grid(True, alpha=0.3)
    ax.legend()
    fig.tight_layout()
    fig.savefig("loss_curve.png")
    plt.close(fig)
```

## C++ STL to Python DSA Mapping & Complexity

| C++ STL | Python Equivalent | Key Operations | Avg Complexity |
| :--- | :--- | :--- | :--- |
| `vector<T>` / `stack<T>` | `list` | `append`, `pop()`, `v[i]` | `O(1)` amortized |
| `deque<T>` / `queue<T>` | `collections.deque` | `append`, `appendleft`, `pop`, `popleft` | `O(1)` |
| `unordered_set<T>` | `set` / `frozenset` | `add`, `discard`, `x in s` | `O(1)` avg, `O(N)` worst |
| `unordered_map<K, V>` | `dict` / `defaultdict` / `Counter` | `d[k]`, `d.get(k)`, `d.pop(k)` | `O(1)` avg, `O(N)` worst |
| `priority_queue<T>` | `heapq` (min-heap; negate for max) | `heappush`, `heappop`, `heapify` (`O(N)`) | `O(log N)` |
| `set` / `multiset` / PBDS | `sortedcontainers.SortedList` | `add`, `discard`, `sl[k]`, `bisect_left` | `O(log N)` |
| `lower_bound` / `upper_bound` | `bisect.bisect_left` / `bisect_right` | Binary search index on sorted sequence | `O(log N)` |
| `dp` memo table | `@functools.cache` | Automatic hash-based top-down DP | `O(1)` avg per state |
| `__builtin_popcountll(x)` | `x.bit_count()` | Count set 1-bits (arbitrary-width `int`) | `O(1)` word ops |
