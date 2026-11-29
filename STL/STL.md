# **C++ STL**

## Containers

### Sequence Containers

> ### Vectors

```cpp
void vectors() {
    vector<int> v;
    v.push_back(1);                                    // Insert at end
    v.emplace_back(2);                                 // Faster in-place insertion
    vector<int> v2(5, 100);                            // 5 elements with value 100
    vector<int> v3 = {1, 2, 3, 4, 5};                  // Initialize with values
    vector<int> v4(v3);                                // Copy constructor
    vector<int> sub(v3.begin() + 1, v3.begin() + 4);   // Subvector {2, 3, 4} [l, r)

    // 2D & 3D vectors (common in Grids & DP)
    int n = 4, m = 5, k = 3;
    vector<vector<int>> grid(n, vector<int>(m, 0));    // n x m grid initialized to 0
    vector<vector<vector<int>>> dp(n, vector<vector<int>>(m, vector<int>(k, -1)));

    cout << v3[0] << endl;                             // Access element (no bounds check)
    cout << v3.at(0) << endl;                          // Access with bounds checking
    cout << v3.front() << endl;                        // First element
    cout << v3.back() << endl;                         // Last element
    int* raw_ptr = v3.data();                          // Underlying C-array pointer

    for (int x : v3) cout << x << " ";                 // Range-based loop (by value)
    for (int &x : v3) x *= 2;                          // Range-based loop (modify by ref)
    for (auto it = v3.begin(); it != v3.end(); ++it) cout << *it << " ";   // Forward iterator
    for (auto it = v3.rbegin(); it != v3.rend(); ++it) cout << *it << " "; // Reverse iterator

    v3.erase(v3.begin());                              // Erase first element — O(N)
    v3.erase(v3.begin(), v3.begin() + 2);              // Erase range [first, last)
    v3.pop_back();                                     // Remove last element — O(1)
    v3.insert(v3.begin(), 5);                          // Insert at position — O(N)
    v3.insert(v3.begin(), 3, 10);                      // Insert 3 copies of 10
    v3.insert(v3.begin(), {1, 2, 3});                  // Insert initializer list
    v3.assign(5, 0);                                   // Replace contents with five 0's (great between test cases)
    v3.clear();                                        // Clear all elements (size = 0, capacity unchanged)

    cout << v3.size() << endl;                         // Current number of elements
    cout << v3.capacity() << endl;                     // Allocated storage capacity
    cout << v3.empty() << endl;                        // Check if empty
    v3.reserve(1000);                                  // Pre-allocate capacity (avoids reallocations)
    v3.resize(10);                                     // Resize to 10 elements (default-initialized)
    v3.resize(15, 100);                                // Resize to 15, fill new slots with 100
    v3.shrink_to_fit();                                // Release unused capacity

    // Swap two vectors in O(1)
    vector<int> a = {1, 2}, b = {3, 4};
    a.swap(b);                                         // a is {3, 4}, b is {1, 2}

    // Space-optimized bit vector (1 bit per bool, uses proxy references)
    vector<bool> vis(100, false);
}
```

> ### Arrays

```cpp
void arrays() {
    array<int, 5> arr = {1, 2, 3, 4, 5};  // Fixed-size stack-allocated array

    cout << arr[0] << endl;               // Access element (no bounds checking)
    cout << arr.at(0) << endl;            // Access with bounds checking
    cout << arr.front() << endl;          // First element
    cout << arr.back() << endl;           // Last element
    cout << arr.size() << endl;           // Size of array (compile-time constant)
    cout << arr.empty() << endl;          // True only if N == 0

    sort(arr.begin(), arr.end());         // Works seamlessly with STL algorithms
    arr.fill(10);                         // Fill entire array with 10

    // Get raw pointer to data
    int* data = arr.data();

    // Swap two arrays of same type and size — O(N)
    array<int, 5> arr2 = {6, 7, 8, 9, 10};
    arr.swap(arr2);
}
```

> ### Deque (Double-ended Queue)

```cpp
void deques() {
    deque<int> dq;
    dq.push_back(1);                      // Insert at back — O(1)
    dq.push_front(2);                     // Insert at front — O(1)
    dq.emplace_back(3);                   // Faster back insertion
    dq.emplace_front(4);                  // Faster front insertion

    cout << dq[0] << endl;                // Random access — O(1)
    cout << dq.at(0) << endl;             // Access with bounds checking
    cout << dq.front() << endl;           // First element
    cout << dq.back() << endl;            // Last element

    dq.pop_back();                        // Remove from back — O(1)
    dq.pop_front();                       // Remove from front — O(1)
    dq.insert(dq.begin() + 1, 5);         // Insert at position — O(N)
    dq.erase(dq.begin());                 // Erase element
    dq.erase(dq.begin(), dq.begin() + 2); // Erase range

    cout << dq.size() << endl;            // Size of deque
    cout << dq.empty() << endl;           // Check if empty
    dq.clear();                           // Clear deque
    dq.resize(10);                        // Resize
}
```

> ### List (Doubly Linked List)

```cpp
void lists() {
    list<int> lst;
    lst.push_back(1);                     // Insert at back — O(1)
    lst.push_front(2);                    // Insert at front — O(1)
    lst.emplace_back(3);                  // Faster back insertion
    lst.emplace_front(4);                 // Faster front insertion

    cout << lst.front() << endl;          // First element
    cout << lst.back() << endl;           // Last element

    auto it = lst.begin();
    advance(it, 2);                       // Move iterator forward — O(K)
    lst.insert(it, 5);                    // Insert before iterator — O(1)
    lst.erase(lst.begin());               // Erase at iterator — O(1)

    lst.pop_back();                       // Remove from back
    lst.pop_front();                      // Remove from front
    lst.remove(5);                        // Remove all instances of value 5

    list<int> lst2 = {5, 2, 9, 1, 8};
    lst2.sort();                          // Member sort — O(N log N) (std::sort won't work!)
    lst2.unique();                        // Remove consecutive duplicates
    lst2.reverse();                       // Reverse the list — O(N)

    // O(1) splice (key operation for LRU Cache implementation!)
    list<int> lst3 = {100, 200};
    lst.splice(lst.begin(), lst3);        // Move all elements from lst3 to front of lst
    // Move single node 'it' within same list to front in O(1):
    // lst.splice(lst.begin(), lst, it);

    cout << lst.size() << endl;           // Size of list
    lst.clear();                          // Clear list
    cout << lst.empty() << endl;          // Check if empty
}
```

> ### Forward_list (Singly Linked List)

```cpp
void forward_lists() {
    forward_list<int> fl = {1, 2, 3};
    fl.push_front(0);                                // Insert at front — O(1)
    fl.emplace_front(-1);                            // Faster front insertion

    cout << fl.front() << endl;                      // First element

    fl.insert_after(fl.begin(), 4);                  // Insert after position
    fl.erase_after(fl.begin());                      // Erase element after position
    fl.insert_after(fl.before_begin(), -2);          // Insert before first element

    fl.remove(2);                                    // Remove all instances of value
    fl.remove_if([](int x) { return x < 0; });       // Remove based on predicate

    fl.sort();                                       // Sort the list
    fl.unique();                                     // Remove consecutive duplicates
    fl.reverse();                                    // Reverse the list

    forward_list<int> fl2 = {10, 20};
    fl.splice_after(fl.begin(), fl2);                // Move elements after pos from fl2

    // Note: forward_list has NO size() function to save memory
    fl.clear();                                      // Clear list
    cout << fl.empty() << endl;                      // Check if empty
}
```

### Associative Containers

> ### Sets & Multisets

```cpp
void sets() {
    set<int> s;                        // Ordered unique elements (Red-Black Tree, O(log N) ops)
    s.insert(1);                       // Insert element
    s.emplace(2);                      // Construct in-place
    s.insert({3, 4, 5});               // Insert multiple elements

    // Min & Max elements in O(1) / O(log N)
    if (!s.empty()) {
        int mini = *s.begin();         // Smallest element
        int maxi = *s.rbegin();        // Largest element (or *prev(s.end()))
    }

    auto it = s.find(1);               // Find element — O(log N)
    if (it != s.end()) cout << *it << endl;

    cout << s.count(1) << endl;        // Check existence (0 or 1)
    // bool exists = s.contains(1);    // C++20 cleaner membership check

    // IMPORTANT: Always use member s.lower_bound(x), NOT std::lower_bound(s.begin(), s.end(), x)
    // Member version is O(log N); std::lower_bound on set is O(N)!
    auto lb = s.lower_bound(3);        // First element >= 3
    auto ub = s.upper_bound(3);        // First element > 3
    auto range = s.equal_range(3);     // Pair of {lb, ub}

    s.erase(1);                        // Erase by value — O(log N)
    if (auto it2 = s.find(2); it2 != s.end()) s.erase(it2); // Erase by iterator — O(1) amortized
    s.erase(s.begin(), s.find(4));     // Erase range [first, 4)

    cout << s.size() << endl;          // Size of set
    cout << s.empty() << endl;         // Check if empty
    s.clear();                         // Clear set

    // Descending order set
    set<int, greater<int>> desc_set;

    // Custom comparator set (e.g., sort pairs by second ascending, then first ascending)
    auto cmp = [](const pair<int, int>& a, const pair<int, int>& b) {
        if (a.second != b.second) return a.second < b.second;
        return a.first < b.first;
    };
    set<pair<int, int>, decltype(cmp)> custom_set(cmp);

    // Multiset allows duplicates (great for sliding window medians / dynamic min-max)
    multiset<int> ms = {1, 1, 1, 2, 3};
    cout << ms.count(1) << endl;       // O(log N + count) — avoid in tight loops if many duplicates!

    // Erase ONLY ONE occurrence of 1:
    if (auto hit = ms.find(1); hit != ms.end()) {
        ms.erase(hit);                 // Now two 1's remain
    }
    // Erase ALL occurrences of 1:
    ms.erase(1);                       // Removes all remaining 1's
}
```

> ### Maps & Multimaps

```cpp
void maps() {
    map<int, string> mp;               // Ordered key-value pairs (Red-Black Tree, O(log N) ops)
    mp.insert({1, "one"});             // Insert pair
    mp.insert(make_pair(2, "two"));    // Insert using make_pair
    mp[3] = "three";                   // Insert or overwrite
    mp.emplace(4, "four");             // Construct in-place

    // WARNING: mp[key] inserts a default value ("", 0) if 'key' does NOT exist!
    cout << mp[1] << endl;             // Access / default-insert
    cout << mp.at(1) << endl;          // Safe read-only access (throws out_of_range if missing)

    // C++17 Structured Bindings (cleanest way to iterate)
    for (const auto& [key, val] : mp) {
        cout << key << " -> " << val << endl;
    }

    for (auto it = mp.begin(); it != mp.end(); ++it) {
        cout << it->first << " " << it->second << endl;
    }

    // Frequency counting idiom
    map<int, int> freq;
    for (int x : {5, 2, 5, 1, 2, 5}) freq[x]++;

    auto it = mp.find(1);              // Find by key — O(log N)
    if (it != mp.end()) {
        cout << it->second << endl;
        mp.erase(it);                  // Remove by iterator
    }

    cout << mp.count(2) << endl;       // Check if key exists (0 or 1)
    mp.erase(2);                       // Remove by key

    auto lb = mp.lower_bound(3);       // First key >= 3
    auto ub = mp.upper_bound(3);       // First key > 3
    auto range = mp.equal_range(3);    // Pair of {lb, ub}

    cout << mp.size() << endl;         // Size of map
    cout << mp.empty() << endl;        // Check if empty
    mp.clear();                        // Clear map

    // Descending key order
    map<int, string, greater<int>> desc_mp;

    // Multimap allows duplicate keys (no operator[]!)
    multimap<int, string> mmp;
    mmp.insert({1, "one"});
    mmp.insert({1, "first"});          // Both entries exist

    cout << mmp.count(1) << endl;      // Count entries with key = 1

    auto eq = mmp.equal_range(1);      // Iterate over all entries with key = 1
    for (auto itr = eq.first; itr != eq.second; ++itr) {
        cout << itr->second << endl;
    }
}
```

### Unordered Containers

> ### Unordered_set (Hash Set)

```cpp
void unordered_sets() {
    unordered_set<int> us;             // Hash-based unique elements — O(1) avg, O(N) worst
    us.insert(1);                      // Insert element
    us.emplace(2);                     // Insert element
    us.insert({3, 4, 5});

    auto it = us.find(1);              // Find element — O(1) average
    if (it != us.end()) us.erase(it);  // Erase by iterator
    us.erase(2);                       // Erase by value

    cout << us.count(3) << endl;       // Check if exists (0 or 1)

    cout << us.size() << endl;         // Size of unordered_set
    cout << us.empty() << endl;        // Check if empty
    us.clear();                        // Clear unordered_set

    // Performance tuning (crucial to prevent TLE from rehashing)
    us.max_load_factor(0.7f);          // Set max load factor before reserve
    us.reserve(1000);                  // Pre-allocate buckets for ~1000 elements
    cout << us.load_factor() << endl;  // Average elements per bucket
    us.rehash(100);                    // Set minimum number of buckets
    cout << us.bucket_count() << endl; // Total number of buckets

    // Multiset version
    unordered_multiset<int> ums;
    ums.insert(1);
    ums.insert(1);                     // Contains two 1's
}
```

> ### Unordered_map & Custom Hash

```cpp
// 1. Custom Hash for pair<int, int> (C++ has no default std::hash for std::pair!)
struct PairHash {
    size_t operator()(const pair<int, int>& p) const {
        return hash<long long>()(((long long)p.first << 32) ^ (unsigned int)p.second);
    }
};

// 2. Anti-Collision Custom Hash (prevents O(N^2) adversarial hash blowups in CP/OAs)
struct SafeHash {
    static uint64_t splitmix64(uint64_t x) {
        x += 0x9e3779b97f4a7c15;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9;
        x = (x ^ (x >> 27)) * 0x94d049bb133111eb;
        return x ^ (x >> 31);
    }
    size_t operator()(uint64_t x) const {
        static const uint64_t FIXED_RANDOM =
            chrono::steady_clock::now().time_since_epoch().count();
        return splitmix64(x + FIXED_RANDOM);
    }
};

void unordered_maps() {
    unordered_map<string, int> um;     // Hash-based key-value pairs — O(1) avg
    um.insert({"apple", 5});
    um["banana"] = 3;                  // Insert or update
    um.emplace("cherry", 10);          // Construct in-place

    cout << um["apple"] << endl;       // Access (inserts 0 if key doesn't exist!)
    cout << um.at("banana") << endl;   // Safe access (throws if key doesn't exist)

    auto it = um.find("apple");        // Find by key — O(1) avg
    if (it != um.end()) {
        cout << it->second << endl;
        um.erase(it);                  // Remove by iterator
    }

    cout << um.count("cherry") << endl; // Check if key exists
    um.erase("cherry");                // Remove by key

    for (const auto& [k, v] : um) {
        cout << k << ": " << v << endl;
    }

    cout << um.size() << endl;
    cout << um.empty() << endl;
    um.clear();

    // Using custom hashes:
    unordered_map<pair<int, int>, int, PairHash> grid_seen;
    grid_seen[{2, 3}] = 1;

    unordered_map<long long, int, SafeHash> safe_mp;
    safe_mp.reserve(1 << 15);
    safe_mp.max_load_factor(0.25f);

    // Multimap version
    unordered_multimap<string, int> umm;
    umm.insert({"apple", 1});
    umm.insert({"apple", 2});          // Both entries exist

    auto range = umm.equal_range("apple");
    for (auto itr = range.first; itr != range.second; ++itr) {
        cout << itr->second << endl;
    }
}
```

### Container Adaptors

> ### Stack (LIFO)

```cpp
void stacks() {
    stack<int> st;                     // Uses std::deque<int> underneath by default
    st.push(1);                        // Push element — O(1)
    st.emplace(2);                     // Construct in-place — O(1)

    cout << st.top() << endl;          // View top element — O(1)
    st.pop();                          // Remove top element (returns void!) — O(1)

    cout << st.size() << endl;         // Size of stack
    cout << st.empty() << endl;        // Check if empty

    // Custom underlying containers (vector is often cache-friendlier for monotonic stacks)
    stack<int, vector<int>> st_vec;
    stack<int, list<int>> st_list;
}
```

> ### Queue (FIFO)

```cpp
void queues() {
    queue<int> q;                      // Uses std::deque<int> underneath by default
    q.push(1);                         // Push at back — O(1)
    q.emplace(2);                      // Construct in-place — O(1)

    cout << q.front() << endl;          // First element — O(1)
    cout << q.back() << endl;           // Last element — O(1)
    q.pop();                           // Remove front element (returns void!) — O(1)

    cout << q.size() << endl;          // Size of queue
    cout << q.empty() << endl;         // Check if empty

    // Queue with list as underlying container (vector cannot be used — no pop_front!)
    queue<int, list<int>> q_list;
}
```

> ### Priority_queue (Heap)

```cpp
void priority_queues() {
    // 1. Max Heap (default) — largest element on top
    priority_queue<int> pq;
    pq.push(3);                        // O(log N)
    pq.push(1);
    pq.push(5);
    pq.emplace(4);

    cout << pq.top() << endl;          // Get max element (5) — O(1)
    pq.pop();                          // Remove top element — O(log N)

    // O(N) heapify directly from an existing vector (faster than N pushes!)
    vector<int> nums = {3, 1, 5, 4};
    priority_queue<int> pq_fast(nums.begin(), nums.end());

    // 2. Min Heap — smallest element on top
    priority_queue<int, vector<int>, greater<int>> min_pq;
    min_pq.push(3);
    min_pq.push(1);
    min_pq.push(5);
    cout << min_pq.top() << endl;      // 1

    // Min Heap of pairs (standard for Dijkstra: {dist, node})
    using P = pair<long long, int>;
    priority_queue<P, vector<P>, greater<P>> dijkstra_pq;
    dijkstra_pq.push({0LL, 1});

    // 3. Custom Comparator (NOTE: comparator returns true if 'a' has LOWER priority than 'b'!)
    // Example: Min heap ordered by second element
    auto pair_comp = [](const pair<int, int>& a, const pair<int, int>& b) {
        return a.second > b.second;    // '>' puts smaller 'second' at the top!
    };
    priority_queue<pair<int, int>, vector<pair<int, int>>, decltype(pair_comp)> custom_pq(pair_comp);

    custom_pq.push({1, 5});
    custom_pq.push({2, 3});
    custom_pq.push({3, 4});
    cout << custom_pq.top().first << endl; // 2 (lowest second value = 3)

    // Underlying container must support random-access iterators (vector or deque, NOT list)
    priority_queue<int, deque<int>> pq_deque;

    // Destructive traversal
    while (!pq_fast.empty()) {
        cout << pq_fast.top() << " ";
        pq_fast.pop();
    }
}
```

### Policy-Based Data Structures (GCC Ordered Set)

> ### Ordered Set (`__gnu_pbds`)

```cpp
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace __gnu_pbds;

// Supports all std::set operations PLUS O(log N) indexing & rank queries!
template <typename T>
using ordered_set = tree<T, null_type, less<T>, rb_tree_tag, tree_order_statistics_node_update>;

// For duplicates, use pair<T, int> {value, unique_id} instead of less_equal<T> (safer erase!)
using ordered_multiset = ordered_set<pair<int, int>>;

void pbds_demo() {
    ordered_set<int> os;
    os.insert(10);
    os.insert(20);
    os.insert(30);

    // 1. find_by_order(k): iterator to k-th smallest element (0-indexed) — O(log N)
    cout << *os.find_by_order(0) << endl;   // 10
    cout << *os.find_by_order(2) << endl;   // 30

    // 2. order_of_key(x): count of elements strictly smaller than x — O(log N)
    cout << os.order_of_key(25) << endl;    // 2 (elements 10 and 20 are < 25)
    cout << os.order_of_key(20) << endl;    // 1 (element 10 is < 20)
}
```

## Iterators

```cpp
void iterators_demo() {
    vector<int> v = {10, 20, 30, 40, 50};

    // Forward iterators
    auto it = v.begin();                    // Iterator to first element
    auto end = v.end();                     // Iterator past the last element

    cout << *it << endl;                    // Dereference iterator (10)
    cout << *(it + 2) << endl;              // Random access (30 — random-access iterators only)
    ++it;                                   // Move to next element
    advance(it, 2);                         // Move forward by 2 (O(1) random-access, O(K) bidirectional)

    // Distance / Index extraction (O(1) for vector/deque/string, O(N) for set/map/list)
    int idx = distance(v.begin(), it);      // Equivalent to (it - v.begin()) for vectors

    // Non-mutating helper functions (return a new iterator without modifying 'it')
    auto next_it = next(it);                // Next element (or next(it, k))
    auto prev_it = prev(it);                // Previous element (e.g., *prev(s.end()) for max in set)

    // Reverse iterators
    auto rit = v.rbegin();                  // Points to last element (50)
    auto rend = v.rend();                   // Past-the-front
    cout << *rit << endl;
    ++rit;                                  // Moves backward to 40!

    // Const iterators (read-only)
    auto cit = v.cbegin();
    auto cend = v.cend();

    // Iterator adapters
    vector<int> v2;
    copy(v.begin(), v.end(), back_inserter(v2));      // Appends via push_back
    auto insert_it = inserter(v2, v2.begin() + 2);    // Inserts at given position
    *insert_it = 99;

    // Iterator hierarchy:
    // Input / Output -> Forward (unordered_*, forward_list)
    // -> Bidirectional (list, set, map) -> Random Access (vector, deque, string, array)
}
```

## Algorithms

```cpp
void algorithms() {
    vector<int> v = {4, 2, 5, 1, 3};

    // 1. Non-modifying sequence operations
    all_of(v.begin(), v.end(), [](int x) { return x > 0; });       // True if all > 0
    any_of(v.begin(), v.end(), [](int x) { return x % 2 == 0; });  // True if any even
    none_of(v.begin(), v.end(), [](int x) { return x < 0; });      // True if none < 0

    for_each(v.begin(), v.end(), [](int& x) { x *= 2; });          // Mutate in-place

    int cnt = count(v.begin(), v.end(), 2);                        // Count occurrences of 2
    int evens = count_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; });

    auto it = find(v.begin(), v.end(), 4);                         // Linear search — O(N)
    auto it2 = find_if(v.begin(), v.end(), [](int x) { return x > 3; });

    // 2. Modifying sequence operations
    vector<int> v2;
    copy_if(v.begin(), v.end(), back_inserter(v2), [](int x) { return x > 4; });

    // Transform (map operation)
    transform(v.begin(), v.end(), v.begin(), [](int x) { return x + 1; });

    replace(v.begin(), v.end(), 3, 10);                            // Replace all 3's with 10
    replace_if(v.begin(), v.end(), [](int x) { return x < 5; }, 0);

    fill(v.begin(), v.end(), 7);                                   // Fill range with 7
    iota(v.begin(), v.end(), 0);                                   // Fill with 0, 1, 2, 3, 4 (great for DSU parent[]!)

    // Erase-Remove idiom (std::remove shifts elements & returns new logical end)
    v.erase(remove(v.begin(), v.end(), 3), v.end());
    v.erase(remove_if(v.begin(), v.end(), [](int x) { return x < 2; }), v.end());

    // Coordinate compression / deduplication idiom (MUST sort before unique!)
    sort(v.begin(), v.end());
    v.erase(unique(v.begin(), v.end()), v.end());

    reverse(v.begin(), v.end());                                   // Reverse in-place — O(N)
    rotate(v.begin(), v.begin() + 1, v.end());                     // Left-rotate by 1 (v[1] becomes v[0])

    // Modern random shuffle (random_shuffle was removed in C++17!)
    mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
    shuffle(v.begin(), v.end(), rng);

    // 3. Sorting & Order Statistics
    sort(v.begin(), v.end());                                      // Ascending — O(N log N) Introsort
    sort(v.begin(), v.end(), greater<int>());                      // Descending
    stable_sort(v.begin(), v.end());                               // Preserves relative order of ties

    // Custom comparator (MUST define strict weak ordering: return false when a == b!)
    vector<pair<int, int>> intervals = { {1, 4}, {2, 3}, {1, 2} };
    sort(intervals.begin(), intervals.end(), [](const auto& a, const auto& b) {
        if (a.second != b.second) return a.second < b.second;      // Sort by end ascending
        return a.first < b.first;                                  // Tie-break by start ascending
    });

    partial_sort(v.begin(), v.begin() + 3, v.end());               // Smallest 3 sorted at front — O(N log K)
    nth_element(v.begin(), v.begin() + 2, v.end());                // Places index 2 at its sorted spot — O(N) avg (QuickSelect!)

    bool sorted = is_sorted(v.begin(), v.end());

    // 4. Binary Search (ONLY on sorted ranges — O(log N))
    sort(v.begin(), v.end());
    bool exists = binary_search(v.begin(), v.end(), 3);            // True / False
    auto lb = lower_bound(v.begin(), v.end(), 3);                  // First element >= 3
    auto ub = upper_bound(v.begin(), v.end(), 3);                  // First element > 3
    int lb_idx = lb - v.begin();                                   // 0-based index
    int freq_of_3 = ub - lb;                                       // Count of 3 in O(log N)

    // 5. Min / Max & Numeric (<numeric>)
    swap(v[0], v[1]);
    int best = max({10, 25, 7, 42});                               // Initializer-list min/max!
    int clamped = clamp(120, 0, 100);                              // Clamps to [0, 100] -> 100 (C++17)

    int mini = *min_element(v.begin(), v.end());
    int maxi = *max_element(v.begin(), v.end());
    auto [min_it, max_it] = minmax_element(v.begin(), v.end());

    // IMPORTANT: Pass 0LL (not 0!) to prevent 32-bit integer overflow!
    long long sum = accumulate(v.begin(), v.end(), 0LL);
    long long prod = accumulate(v.begin(), v.end(), 1LL, multiplies<long long>());

    vector<int> pref(v.size()), diff(v.size());
    partial_sum(v.begin(), v.end(), pref.begin());                 // Prefix sums
    adjacent_difference(v.begin(), v.end(), diff.begin());         // Adjacent differences
    int dot = inner_product(v.begin(), v.end(), pref.begin(), 0);  // Dot product

    // 6. Merging & Set Operations (on sorted ranges — O(N + M))
    vector<int> a = {1, 2, 3, 5, 7}, b = {2, 4, 5, 6, 8}, merged;
    merge(a.begin(), a.end(), b.begin(), b.end(), back_inserter(merged));

    vector<int> uni, inter, diff_set, sym_diff;
    set_union(a.begin(), a.end(), b.begin(), b.end(), back_inserter(uni));
    set_intersection(a.begin(), a.end(), b.begin(), b.end(), back_inserter(inter));
    set_difference(a.begin(), a.end(), b.begin(), b.end(), back_inserter(diff_set));
    set_symmetric_difference(a.begin(), a.end(), b.begin(), b.end(), back_inserter(sym_diff));

    // 7. In-place Heap Operations on std::vector
    vector<int> h = {9, 1, 4, 7, 3};
    make_heap(h.begin(), h.end());                                 // O(N) max-heapify
    pop_heap(h.begin(), h.end()); h.pop_back();                    // Pop max
    h.push_back(8); push_heap(h.begin(), h.end());                 // Push element
    sort_heap(h.begin(), h.end());                                 // Heap sort ascending

    // 8. Permutations (SORT FIRST to visit ALL permutations!)
    vector<int> p = {3, 1, 2};
    sort(p.begin(), p.end());
    do {
        // process permutation p
    } while (next_permutation(p.begin(), p.end()));
    prev_permutation(p.begin(), p.end());
}
```

## Math, Bit Built-ins & Limits

```cpp
void math_and_bits() {
    // 1. Math & Numeric (<numeric>, <cmath>)
    int g = gcd(12, 18);                        // 6 (C++17 std::gcd; GCC also has __gcd)
    long long l = lcm(12LL, 18LL);              // 36 (C++17 std::lcm)

    long long ceil_div = (17 + 5 - 1) / 5;      // Safe integer ceiling division (for a >= 0, b > 0) -> 4
    double root = sqrt(25.0), croot = cbrt(27.0);
    double fl = floor(3.7), cl = ceil(3.2), rd = round(3.5);
    double lg2 = log2(1024.0), lg10 = log10(1000.0), dist = hypot(3.0, 4.0); // 5.0

    // 2. GCC Bit Manipulation Built-ins — O(1) CPU instructions!
    // Always use 'll' suffix for 64-bit long long!
    int x = 40;                                 // Binary: 00...00101000
    long long y = 1LL << 50;

    int ones   = __builtin_popcount(x);         // Number of set bits (1s) -> 2
    int ones64 = __builtin_popcountll(y);       // 64-bit popcount -> 1

    int clz    = __builtin_clz(x);              // Leading zeros (UNDEFINED for x == 0!) -> 26
    int ctz    = __builtin_ctz(x);              // Trailing zeros (power of 2 factor, UNDEFINED for x == 0!) -> 3
    int clz64  = __builtin_clzll(y);            // 64-bit leading zeros
    int ctz64  = __builtin_ctzll(y);            // 64-bit trailing zeros -> 50

    int par    = __builtin_parity(x);           // 1 if odd number of set bits, else 0
    int msb    = __lg(x);                       // Index of highest set bit (floor(log2(x))) -> 5

    // C++20 <bit> portable equivalents (require UNSIGNED types: uint32_t / uint64_t):
    // popcount(ux), countl_zero(ux), countr_zero(ux), bit_width(ux), has_single_bit(ux)

    // 3. Limits, Constants & Raw Array Initialization (<climits>, <cstring>)
    int inf32 = INT_MAX;                        // ~2.14 * 10^9  (2147483647)
    int min32 = INT_MIN;                        // -2147483648
    long long inf64 = LLONG_MAX;                // ~9.22 * 10^18
    const int MOD = 1e9 + 7;                    // Standard prime modulus (or 998244353)
    const int INF = 0x3f3f3f3f;                 // ~1.06 * 10^9 (INF + INF doesn't overflow int!)

    int dp[100][100];
    memset(dp, -1, sizeof(dp));                 // Byte-wise fill: ONLY reliable for 0, -1, and 0x3f!
    memset(dp, 0, sizeof(dp));                  // All 0
    memset(dp, 0x3f, sizeof(dp));               // Every int becomes 0x3f3f3f3f (~1e9)
    // For arbitrary values (e.g. 5), NEVER use memset — use std::fill(&dp[0][0], &dp[0][0] + 100*100, 5);
}
```

## Strings

```cpp
void strings() {
    string s = "hello world";
    string s2("hello");                         // Constructor
    string s3 = s2;                             // Copy
    string s4 = move(s3);                       // Move in O(1)
    string s5(10, 'a');                         // "aaaaaaaaaa"
    string s6 = s.substr(0, 5);                 // substr(start_pos, LENGTH) -> "hello" (NOT end_pos!)
    string s7 = s.substr(6);                    // From index 6 to end -> "world"

    s.push_back('!');                           // Add char at end — O(1) amortized
    s.pop_back();                               // Remove last char — O(1)
    s.append(" there");                         // Append string
    s.append(3, '!');                           // Append 3 copies of '!'
    s += " and more";                           // Concatenate in-place (avoid s = s + ch inside loops — that's O(N^2)!)

    s.insert(6, "beautiful ");                  // Insert at index 6
    s.erase(6, 10);                             // Erase 10 characters starting at index 6
    s.replace(0, 5, "hi");                      // Replace 5 chars from index 0 with "hi"

    reverse(s.begin(), s.end());                // Reverse string in-place
    sort(s.begin(), s.end());                   // Sort characters lexicographically

    cout << s.length() << " " << s.size() << endl;
    cout << s.empty() << endl;

    // Searching (returns index or string::npos if not found)
    s = "hello world";
    size_t pos = s.find("world");               // First occurrence -> 6
    if (pos != string::npos) cout << "Found at: " << pos << endl;

    cout << s.rfind("o") << endl;               // Last occurrence -> 7
    cout << s.find_first_of("aeiou") << endl;   // First vowel index -> 1
    cout << s.find_last_of("aeiou") << endl;    // Last vowel index -> 7
    cout << s.find_first_not_of("hel ") << endl;// First char not in set -> 4 ('o')
    // s.starts_with("he"); s.ends_with("ld");  // C++20 prefix / suffix checks

    // Character classification & conversion (<cctype>)
    char ch = 'A';
    isalnum(ch); isalpha(ch); isdigit(ch); islower(ch); isupper(ch); isspace(ch); ispunct(ch);
    char low = tolower(ch), up = toupper('a');
    int digit_val = '7' - '0';                  // Char digit -> int (7)
    int alpha_idx = 'c' - 'a';                  // 'a'..'z' -> 0..25 (2)

    // String <-> Number conversions
    int n = stoi("123");                        // Also stol, stoll, stoull, stof, stod
    int bin_val = stoi("1011", nullptr, 2);     // Parse base-2 binary string -> 11
    int hex_val = stoi("FF", nullptr, 16);      // Parse base-16 hex string -> 255
    string str = to_string(12345);              // Number -> string

    // Line input & Delimiter splitting with stringstream (<sstream>)
    // Note: If using getline(cin, line) right after `cin >> x`, call `cin >> ws;` or `cin.ignore();` first!
    string csv = "apple,banana,cherry";
    stringstream ss(csv);
    string token;
    vector<string> parts;
    while (getline(ss, token, ',')) {           // Split string by ',' delimiter
        parts.push_back(token);
    }

    // Whitespace tokenization
    stringstream parser("123 3.14 Hello");
    int i; double d; string word;
    parser >> i >> d >> word;
}
```

## Utility Components & Modern C++

```cpp
void utility_components() {
    // 1. PAIR & STRUCTURED BINDINGS (C++17)
    pair<int, string> p = {1, "one"};
    auto [id, label] = p;                       // Unpack directly!
    auto p2 = make_pair(2, "two");
    p2.swap(p);                                 // Pairs compare lexicographically (first, then second)

    // 2. TUPLE
    tuple<int, string, double> t = {1, "one", 1.1};
    cout << get<0>(t) << " " << get<1>(t) << " " << get<2>(t) << endl;
    auto [num, name, score] = t;                // Structured binding unpack (cleaner than std::tie)

    // 3. BITSET (Compile-time fixed size N; operations run in O(N / 64)!)
    bitset<8> bits("10101010");                 // Index 0 is the RIGHTMOST bit (LSB)!
    bitset<8> mask(42);                         // Construct from integer
    cout << bits[0] << endl;                    // Access 0-th bit (LSB)
    cout << bits.count() << endl;               // Count set bits (popcount)
    cout << bits.any() << " " << bits.none() << " " << bits.all() << endl;
    bits.set(1);                                // Set bit 1 to 1
    bits.reset(2);                              // Set bit 2 to 0
    bits.flip(0);                               // Toggle bit 0 (bits.flip() toggles all)
    bitset<8> res = (bits & mask) | (bits ^ (mask << 1));
    cout << bits.to_string() << " " << bits.to_ullong() << endl;

    // 4. LAMBDAS & RECURSIVE LAMBDAS (Huge saver for DFS / Tree / Graph problems!)
    int factor = 3;
    auto scale = [factor](int x) { return x * factor; };   // Capture by value [=] or reference [&]

    int n = 5;
    vector<vector<int>> adj(n);
    vector<int> subtree_sz(n, 0);

    // Self-referencing generic lambda (C++14+, zero std::function overhead!)
    auto dfs = [&](auto&& self, int u, int parent) -> void {
        subtree_sz[u] = 1;
        for (int v : adj[u]) {
            if (v != parent) {
                self(self, v, u);
                subtree_sz[u] += subtree_sz[v];
            }
        }
    };
    dfs(dfs, 0, -1);

    // Alternative recursive lambda using std::function (<functional>):
    // function<void(int, int)> dfs_fn = [&](int u, int p) { ... };

    // 5. SMART POINTERS (<memory>)
    unique_ptr<int> uptr = make_unique<int>(10);           // Exclusive ownership
    shared_ptr<int> sptr = make_shared<int>(20);           // Reference counted
    weak_ptr<int> wptr = sptr;                             // Non-owning observer (breaks cycles)
    if (auto sp = wptr.lock()) cout << *sp << endl;

    // 6. FAST I/O, FLOAT PRECISION & RANDOM GENERATION
    ios::sync_with_stdio(false);
    cin.tie(nullptr);                                      // Use '\n' instead of endl for speed!

    cout << fixed << setprecision(6) << 3.1415926535 << '\n';

    mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
    long long rand_in_range = uniform_int_distribution<long long>(1, 1e9)(rng);
}
```

## Container Complexity Cheat Sheet

| Container | Underlying DS | Access | Insert / Erase | Find / Search | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vector<T>` | Dynamic Array | `O(1)` | `O(1)` back, `O(N)` mid | `O(N)` (`O(log N)` sorted) | Best cache locality |
| `deque<T>` | Chunked Array | `O(1)` | `O(1)` front/back, `O(N)` mid | `O(N)` | Sliding window / 0-1 BFS |
| `list<T>` | Doubly Linked List | `O(N)` | `O(1)` at iterator | `O(N)` | `O(1)` `splice` for LRU Cache |
| `stack` / `queue` | Adaptor (`deque`) | `O(1)` top/front | `O(1)` | — | LIFO / FIFO |
| `priority_queue` | Binary Heap (`vector`) | `O(1)` top | `O(log N)` | — | `O(N)` build from range |
| `set` / `map` | Red-Black Tree | — | `O(log N)` | `O(log N)` | Sorted; `lower_bound` supported |
| `multiset` / `multimap` | Red-Black Tree | — | `O(log N)` | `O(log N)` | `erase(it)` deletes 1; `erase(val)` deletes all |
| `unordered_set` / `map` | Hash Table | — | `O(1)` avg, `O(N)` worst | `O(1)` avg, `O(N)` worst | Use `reserve()` + `SafeHash` if needed |
| `ordered_set` (PBDS) | RB-Tree + Sizes | `O(log N)` by idx | `O(log N)` | `O(log N)` | `find_by_order(k)` & `order_of_key(x)` |
