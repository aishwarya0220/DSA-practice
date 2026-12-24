Patterns 

1) Hash Set

"Does this value exist?"
"Have I seen this value before?"
"Remove duplicates"
"Find missing values"
"Find common/unique values"
"Consecutive sequences"

| Functions         | Set operation   | Typical complexity |
| ----------------- | --------------- | -----------------: |
| Create            | `new Set()`     |               O(1) |
| Create from array | `new Set(nums)` |               O(n) |
| Add               | `set.add(x)`    |       O(1) average |
| Check existence   | `set.has(x)`    |       O(1) average |
| Delete            | `set.delete(x)` |       O(1) average |
| Count elements    | `set.size`      |               O(1) |
| Iterate           | `for...of`      |               O(n) |
| Clear             | `set.clear()`   |               O(n) |



2) Matrix based problems

Define the 4 boundaries of matrix(top,bottom,left,right) and work around those boundaries (95% matrix interview problems follow same pattern)


# Divide and conquer algos

follow the template of merge sort wherein modifications are generally made in the combine phase


    var reversePairs = function(nums) {

        function mergeSort(nums){
            if(nums.length <= 1){
                return {
                    sorted: nums,
                    count: 0
                }
            }

            const mid = Math.floor(nums.length/2)

            const left = mergeSort(nums.slice(0, mid));
            const right = mergeSort(nums.slice(mid));

            const merged = []

            let count = left.count + right.count

            let i = 0
            let j = 0

            count += hasCondition(left.sorted, right.sorted)

            while(i < left.sorted.length && j < right.sorted.length){
                if(left.sorted[i] <= right.sorted[j]){
                    merged.push(left.sorted[i++])
                }else{
                    merged.push(right.sorted[j++])
                }
            }
            
            while(i < left.sorted.length){
                merged.push(left.sorted[i++])
            }

            while(j < right.sorted.length){
                merged.push(right.sorted[j++])
            }

            return {
                sorted: merged,
                count: count
            }
        }
        return mergeSort(nums).count
    };

    function hasCondition(left, right){
        let j = 0

        let count = 0

        for(let i = 0; i < left.length; i++){
            while(j < right.length && left[i] > 2 * right[j]){
                j++
            }
            count += j
        }
        return count
    }

the call stack for divide and conquer algo is log n bcoz the list is divided into two halves at every recursive step. eg. we have 8 elements. first recursive branch reaches a base case after 3 divisions. the second branch is processed afterward; thus every recursive call stores state of 4 active calls(includg base case) thus log n is the call stack


3) String JS methods

| Functions              | String operation             | Typical complexity |
| ---------------------- | ---------------------------- | -----------------: |
| Get length             | s.length                     |               O(1) |
| Access character       | s[i]                         |               O(1) |
| Access character       | s.charAt(i)                  |               O(1) |
| Check existence        | s.includes(x)                |               O(n) |
| Find index             | s.indexOf(x)                 |               O(n) |
| Extract portion        | s.slice(start, end)          |               O(k) |
| Extract portion        | s.substring(start, end)      |               O(k) |
| Convert to lowercase   | s.toLowerCase()              |               O(n) |
| Convert to uppercase   | s.toUpperCase()              |               O(n) |
| Remove whitespace      | s.trim()                     |               O(n) |
| Replace                | s.replace(a, b)              |               O(n) |
| Iterate                | for...of                     |               O(n) |

- - String -> Array

| Functions              | String → Array operation     | Typical complexity |
| ---------------------- | ---------------------------- | -----------------: |
| Split characters       | s.split("")                  |               O(n) |
| Split by space         | s.split(" ")                 |               O(n) |
| Split by delimiter     | s.split(",")                 |               O(n) |
| Split by regex         | s.split(/\s+/)               |               O(n) |

- - Array -> String

| Functions              | Array → String operation     | Typical complexity |
| ---------------------- | ---------------------------- | -----------------: |
| Join characters        | arr.join("")                 |               O(n) |
| Join with space        | arr.join(" ")                |               O(n) |
| Join with comma        | arr.join(",")                |               O(n) |
| Join with delimiter    | arr.join("-")                |               O(n) |


Sliding window template for substring search problems - 

- Fixed window size


    function slidingWindow(arr, k) {
        let left = 0;
        let windowSum = 0;
        let result = [];

        for (let right = 0; right < arr.length; right++) {
            // 1. Expand window
            windowSum += arr[right];

            // 2. Maintain window size k
            if (right - left + 1 > k) {
                windowSum -= arr[left];
                left++;
            }

            // 3. Process valid window
            if (right - left + 1 === k) {
                result.push(windowSum);
            }
        }

        return result;
    }


- Variable window size


    function slidingWindow(arr) {
        let left = 0;
        let result = 0;

        for (let right = 0; right < arr.length; right++) {
            // 1. Expand window
            // Add arr[right] to window state

            // 2. Shrink window while condition is invalid
            while (/* invalid condition */) {
                // Remove arr[left] from window state
                left++;
            }

            // 3. Update answer
            result = Math.max(result, right - left + 1);
        }

        return result;
    }


- Counting windows

Exactly K variation: is based on formula Exactly K = At most K − At most (K − 1); the formula is based on set theory; === k condition fails bcoz when shrink left, can skip valid intervals that share the same right endpoint but started at diff left position; eg. subarr with exactly 2 distinct numbers- [1,2,1,3] upon reaching 1,2,1,3 window aint valid so left incremented until valid again(1,3) but in this process, 2,1 is skipped thus difficult to count all valid windows with a single pointer movemt


    var numSubarraysWithSum = function(nums, goal) {
        return atMost(nums, goal) - atMost(nums, goal-1)
    };

    function atMost(nums, goal){
        if(goal < 0) return 0                   // if goal = 0 then atmost(goal-1) is atmost(-1)
        
        let left = 0

        let count = 0

        let sum = 0

        for(let right = 0; right < nums.length; right++){
            sum += nums[right]

            while(sum > goal){
                sum -= nums[left]
                left++
            }

            count += right-left+1
        }
        return count
    }


4) `Backtracking template - 

def backtrack(params):
    if base_case_condition:
        results.append(copy_of_solution)
        return

    for choice in choices:                          for (let choice of getChoices()) {
        if violates_constraints:                        if (isValid(choice, state)) { // Constraint check
            continue

        make_choice                                         current.push()

        backtrack(updated_params)                           backtrack(update-params)

        undo_choice  # backtracking step                    current.pop()

                                                        }
                                                    }

How do you develop the intuition for recursive parameters?
- Don't start by asking: "What parameters should my recursive function have?"

- Instead ask: "What information do I need to remember to describe where I am in the problem?", "What is changing on every recursive call?"

Why calculate recursive call stack? every time a function calls itself, the current function's execution is paused until the recursive call returns. the computer needs to remember which function was called, its local variables, where execution should resume after the recursive call finishes. this info is stored in call stack and each active recursive call occupies some memory

If asked to find unique subsets or combinations from duplicate array, use formula

    if(i > startIdx && candidates[i] === candidates[i-1]){
        continue
    }

allows to check duplicates as child node(lower recursion depth) for the first occurrence but prevents duplicates to act as root node(same recursion depth). eg. [1,1,2] k = 3, startIdx is 0 for the root and each recursive call starts with its own startIdx as i+1; when the root is finally done with its own recursive calls, it moves to next iteration where finally i(1) > 0 and [i] === [i-1] so we skip the duplicate 1 to act as root(if allowed would generate duplicate combinations) and i=2 acts as the new. with i incrementing to 1 after 1st recursive call ends, even though i = startIdx, they both are different variables and startIdx remains 0 bcoz it isnt reassigned(usually done by recursive call). for(let i = startIdx; ...), this means "Initialize i with the current value of startIdx.". it doesnt mean "Make i and startIdx the same variable.". think of it as: let startIdx = 0; let i = startIdx. Changing i doesn't change startIdx.

For permutation problems, since we use 

    if(i > 0 && nums[i] === nums[i-1] && !visited[i-1]) continue

this restricts us from checking the previous number again when we assume its 2nd occurrence as the root of our tree

- For recursive string partitioning problems, we usually use a helper function which is called in each recursive call which validates the currently considered string against the constraints of the problem and returns true/false.

5) Hashmap

map.set(key, value) → Adds/updates a key-value pair.
map.set("a", 10)

map.get(key) → Returns the value associated with the key.
map.get("a") → 10

map.has(key) → Returns true if key exists, otherwise false.
map.has("a") → true

map.delete(key) → Removes the key-value pair.
map.delete("a")

map.size → Returns number of key-value pairs.
map.size → 1

map.clear() → Removes all key-value pairs.

Iteration
map.keys() → Gives all keys.
map.values() → Gives all values.
map.entries() → Gives all [key, value] pairs.

- In a js object, an array is not a good object key bcoz js converts the array[3,4] into a string['3,4']

# Prefix sum

    class Solution {
        longestSubarray(nums, k) {
        const map = new Map

        let maxLength = 0

        let sum = 0

        map.set(0,-1)

        for(let i = 0; i < nums.length; i++){
            sum += nums[i]

            const required = sum - k

            if(map.has(required)){
                const length = i - map.get(required)
                maxLength = Math.max(length, maxLength)
            }

            if(!map.has(sum)){
                map.set(sum, i)
            }
        }
        return maxLength
        }
    }

    function main(){
        const solution = new Solution()
        return solution.longestSubarray(nums)
    }
    console.log(main())



5) Binary Search

TC = log base 2 of n represents the power to which the number 2 must be raised to get n. In simpler terms, it answers the question: "How many times do I have to divide n by 2 before I get down to 1?"

For overflow cases(range b/w low and high is INT_MAX) - use bigInt. Can use formula = low + (high-low)/2

    function binarySearch(arr, target) {
        let left = 0;
        let right = arr.length - 1;

        while (left <= right) {
            let mid = Math.floor((left + right) / 2);

            if (arr[mid] === target) {
                return mid; // Target found
            } else if (arr[mid] < target) {
                left = mid + 1;                 // Search right half
            } else {
                right = mid - 1;                // Search left half
            }
        }

        return -1;                              // Target not found
    }



    // minimize x such that condition(x) is true            // Minimization - find first occurrance of an element in a sorted array with duplicates
    function binarySearch(arr) {
    // decide what is the search space
    // hi should be able to take all possible values in the search space
    // lo points to an invalid value (the negative case of the if condition)
    let lo = -1, hi = arr.length;
    while (lo + 1 < hi) {
        let mid = lo + Math.floor((hi - lo) / 2);
        if (condition(arr, mid)) {              // here cndtn is a helper function that returns true or false based on cndtn like num >= target
        hi = mid
        } else {
        lo = mid;
        }
    }

    // in minimization template, hi contains the return index
    return hi;
    }

    // maximize x such that condition(x) is true            // Maximization - find last occurrance of an element in a sorted array with duplicates
    function binarySearch(arr) {
    // decide what is the search space
    // lo should be able to take all possible values in that search space
    // hi points to an invalid value (the negative case of the if condition)
    let lo = -1, hi = arr.length;
    while (lo + 1 < hi) {
        let mid = lo + Math.floor((hi - lo) / 2);
        if (condition(arr, mid)) {
        lo = mid;
        } else {
        hi = mid;
        }
    }

    // in maximization template, lo contains the return index
    return lo;
    }

    function condition(arr, idx) {
    // some condition on arr[idx]
    // return true or false
    return true;
    }

- Partition Search:

pattern applied when given 2 sorted arrays and need to retrieve or perform some operation without merging

class Solution {
    kthElement(a, b, k) {                   // this code is specific to this prob but the template can be followed for
        if(b.length < a.length){            // other probs like median of 2 sorted arrs
            return kthElement(b, a, k)
        }

        let low = Math.max(0, k-b.length)   // low holds the minimum no of elements we must take from array a
        let high = Math.min(a.length,k)     // high holds maximum no of elements we can take from array a

        while(low <= high){
            const mid = Math.floor((low+high)/2)

            let partitionA = mid
            let partitionB = k - partitionA

            const leftA = partitionA === 0 ? -Infinity : a[partitionA-1]
            const rightA = partitionA === a.length ? Infinity : a[partitionA]
            const leftB = partitionB === 0 ? -Infinity : b[partitionB-1]
            const rightB = partitionB === b.length ? Infinity : b[partitionB]

            if(leftA <= rightB && leftB <= rightA){
                return Math.max(leftA, leftB)
            }

            if(leftA > rightB){
                high = mid - 1
            }else{
                low = mid + 1
            }
        }
    }
}

6) Linked List

JavaScript doesn't have a built-in LinkedList data structure like some languages do. We normally create a Node ourselves:

class ListNode {                        // Singly linked list
    constructor(val) {                  // Each node points forward
        this.val = val;                 // 10 → 20 → 30 → null
        this.next = null;
    }
}

class ListNode {                        // Doubly linked list
    constructor(val) {                  // Each node points both directions
        this.val = val;                 // null ← 10 ⇄ 20 ⇄ 30 → null
        this.next = null;
        this.prev = null;
    }
}

`Basic Traversal - 

    let curr = head;

    while (curr !== null) {
        // do something with curr.val

        curr = curr.next;
    }

`Slow and fast pointers

    let slow = head;
    let fast = head;

    while (fast !== null && fast.next !== null) {
        slow = slow.next;
        fast = fast.next.next;
    }

`Detect a cycle

1 → 2 → 3 → 4
        ↑     ↓
        ← ← ←

    let slow = head;
    let fast = head;

    while (fast !== null && fast.next !== null) {           // if only check fast !== null, fast could be last node thus fast.next will be null and so 
        slow = slow.next;                                   // fast.next.next will run as null.next which crashes the code. if fast.next is a val, then
        fast = fast.next.next;                              // even if fast.next.next = null, it wont crash as fast = null will exit the loop

        if (slow === fast) {
            return true;
        }
    }


` Reverse linked list

Given:
1 → 2 → 3 → 4 → null

Produce:
4 → 3 → 2 → 1 → null // null <- 1 <- 2 <- 3 <- 4

    let prev = null;
    let curr = head;

    while (curr !== null) {
        let next = curr.next;       // save future

        curr.next = prev;           // reverse link

        prev = curr;                // advance prev
        curr = next;                // advance curr
    }


`Remove Node(use dummy)

    const dummy = new ListNode(0);                  // use dummy to avoid head being the node to be removed 
    dummy.next = head;                              // since prev.next = pre.next.next is safe and std practice due to simplicity,
                                                    // dummy handles this edge case just like normal logic
    let prev = dummy;

    while (prev.next !== null) {
        if (/* delete prev.next */) {
            prev.next = prev.next.next;             // doesnt cr8 duplicates, rather removes linkage from the node we want to remove
        } else {
            prev = prev.next;
        }
    }

    return dummy.next;                              // bcoz of .next method on each node, the entire linkage is returned


`Pointers with gap

    let slow = head;
    let fast = head;

    // Create a gap of k
    for (let i = 0; i < k; i++) {
        fast = fast.next;
    }

    // Move together
    while (fast !== null) {
        slow = slow.next;
        fast = fast.next;
    }


`Merge sorted lists

    function mergeTwoLists(list1, list2) {                  // list1/2 point to the first node of the list
        const dummy = new ListNode(0);
        let current = dummy;

        while (list1 !== null && list2 !== null) {
            if (list1.val <= list2.val) {                   
                current.next = list1;                       // list1 instead of list1.val bcoz we compare the val of node but physically link the entire
                list1 = list1.next;                         // node object to the list
            } else {
                current.next = list2;
                list2 = list2.next;
            }

            current = current.next;
        }

        // Attach whatever remains
        if (list1 !== null) {                               // prev.next = list1 attaches that current node and everything connected behind it to your 
            current.next = list1;                           // merged list. don't need to increment list1 = list1.next
        } else {
            current.next = list2;
        }

        return dummy.next;
    }

- DLL

`Delete a node 

node.prev.next = node.next;
node.next.prev = node.prev;

`Insert a node

function insertAfter(node, newNode) {
    newNode.prev = node;
    newNode.next = node.next;

    node.next.prev = newNode;
    node.next = newNode;
}

`Sentinel/dummy nodes                                       // Use sentinel nodes to turn boundary cases into normal cases.

const head = new ListNode(0);
const tail = new ListNode(0);

head.next = tail;
tail.prev = head;           // HEAD ⇄ TAIL

`Forward + backward traversal

A ⇄ B ⇄ C ⇄ D ⇄ E
↑                 ↑
left            right

left = left.next;
right = right.prev;

`LRU Cache skeleton                                     // teaches lot of dll operations

class Node {
    constructor(key, value) {
        this.key = key;
        this.value = value;
        this.prev = null;
        this.next = null;
    }
}

class LRUCache {
    constructor(capacity) {
        this.capacity = capacity;
        this.map = new Map();

        this.head = new Node(0, 0);
        this.tail = new Node(0, 0);

        this.head.next = this.tail;
        this.tail.prev = this.head;
    }

    remove(node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    insertAtEnd(node) {
        node.prev = this.tail.prev;
        node.next = this.tail;

        this.tail.prev.next = node;
        this.tail.prev = node;
    }

    get(key) {
        if (!this.map.has(key)) {
            return -1;
        }

        const node = this.map.get(key);

        this.remove(node);
        this.insertAtEnd(node);

        return node.value;
    }

    put(key, value) {
        if (this.map.has(key)) {
            const node = this.map.get(key);

            node.value = value;

            this.remove(node);
            this.insertAtEnd(node);

            return;
        }

        const node = new Node(key, value);

        this.map.set(key, node);
        this.insertAtEnd(node);

        if (this.map.size > this.capacity) {
            const lru = this.head.next;

            this.remove(lru);
            this.map.delete(lru.key);
        }
    }
}


For a typical singly linked list:

Operation	                Complexity
Access kth element	        O(n)
Search	                    O(n)
Insert at head	            O(1)
Delete at head	            O(1)
Insert after known node	    O(1)
Delete after known node	    O(1)
Insert at tail	            O(n)*
Delete at tail	            O(n)
* If you maintain a tail pointer, insertion at the tail can be O(1)


# Stacks 

useful for DFS

Monotonic stack - A monotonic stack is a specialized stack data structure that keeps its elements in a strictly sorted order—either continuously increasing or decreasing; when monotonically increasing, elements are maintained in increasing order from bottom to top thus 0th idx holds smallest

`Basic syntax 

const stack = [];

stack.push(x);

const top = stack[stack.length - 1];

const removed = stack.pop();

if (stack.length === 0) {
    // empty
}

`Next greater element                                           // similar pattern for previous smaller/gr8er element.

function nextGreater(nums) {
    const result = new Array(nums.length).fill(-1);
    const stack = [];

    for (let i = 0; i < nums.length; i++) {

        while (
            stack.length > 0 &&
            nums[i] > nums[stack[stack.length - 1]]             // < for next smaller
        ) {
            const index = stack.pop();
            result[index] = nums[i];
        }

        stack.push(i);
    }

    return result;
}


function previousSmallerElement(arr) {
  const n = arr.length;
  const result = new Array(n).fill(-1);
  const stack = []; // Stores elements in strictly increasing order

  for (let i = 0; i < n; i++) {
    // Pop elements from the stack that are greater than or equal to the current element
    while (stack.length > 0 && stack[stack.length - 1] >= arr[i]) {
      stack.pop();
    }

    // If the stack is not empty, the top element is the nearest smaller element on the left
    if (stack.length > 0) {
      result[i] = stack[stack.length - 1];
    }

    // Push the current element onto the stack for subsequent iterations
    stack.push(arr[i]);
  }

  return result;
}


`Greedy + Stack (eg. "Remove some elements to make the result smallest/largest.")

function removeKdigits(num, k) {
    const stack = [];

    for (const digit of num) {

        while (
            k > 0 &&
            stack.length &&
            stack[stack.length - 1] > digit
        ) {
            stack.pop();
            k--;
        }

        stack.push(digit);
    }

    while (k > 0) {
        stack.pop();
        k--;
    }

    const result = stack.join("").replace(/^0+/, "");

    return result || "0";
}

`Universal monotonic stack template 

const stack = [];

for (let i = 0; i < n; i++) {

    while (
        stack.length &&
        CONDITION
    ) {
        const j = stack.pop();

        // Resolve answer for j
    }

    stack.push(i);
}


# Queue

useful for BFS

enqueue — add an element to the back

dequeue — remove an element from the front

`Basic syntax

const queue = [];
let front = 0;

queue.push(value);       // enqueue

const value = queue[front++]; // dequeue(O(1)); value references to the element at the front of queue                // shift() uses O(n)

const size = queue.length - front;
const isEmpty = front === queue.length;

`Monotonic Queue or deque(pronounced as deck)

normal queue : 
                add → back
                remove → front

deque(double-ended queue) : 
                add/remove ← front
                add/remove → back


function monotonicQueue(nums, k) {
    const dq = []; // stores indices
    let head = 0;
    const result = [];

    for (let i = 0; i < nums.length; i++) {

        // 1. Remove elements outside the window
        while (head < dq.length && dq[head] <= i - k) {
            head++;
        }

        // 2. Maintain decreasing order
        while (head < dq.length && nums[dq[dq.length - 1]] <= nums[i]) {
            dq.pop();
        }

        // 3. Push current index
        dq.push(i);

        // 4. Get maximum once window is formed
        if (i >= k - 1) {
            result.push(nums[dq[head]]);
        }
    }

    return result;
}


Operation	    Complexity
Enqueue	        O(1)
Dequeue	        O(1)
Peek front	    O(1)
Search	        O(n)
Space	        O(n)


# Greedy

algorithmic approach where you make the best possible choice at the current step, hoping that these locally optimal choices lead to a globally optimal solution; 

- sorting + greedy: Sort the input based on a greedy criterion, then make the best choice in that order; 


function greedySort(arr) {
    arr.sort((a, b) => /* greedy comparator */);

    let result = 0;
    let state = /* initial state */;

    for (const item of arr) {                       // usually [start, end] of input
        if (/* valid greedy choice */) {
            // Make the choice
            result++;

            // Update state
        }
    }

    return result;                                  // O(n logn)
}

- interval greedy: sort intervals then make dcsn based on their start or end times

function intervalGreedy(intervals) {
    intervals.sort((a, b) => a[1] - b[1]);

    let result = 0;
    let boundary = -Infinity;

    for (const [start, end] of intervals) {
        if (start >= boundary) {
            // Accept interval
            boundary = end;
        } else {
            // Reject interval
            result++;
        }
    }

    return result;
}

- two pointers + greedy: skipped

- heap + greedy: Use a priority queue to repeatedly extract the best available candidate

// MinHeap implementation
class MinHeap {
    constructor() {
        this.heap = [];
    }

    push(val) {
        this.heap.push(val);
        let i = this.heap.length - 1;

        while (i > 0) {
            let p = Math.floor((i - 1) / 2);

            if (this.heap[p] <= this.heap[i]) break;

            [this.heap[p], this.heap[i]] =
                [this.heap[i], this.heap[p]];

            i = p;
        }
    }

    pop() {
        if (!this.heap.length) return null;

        const min = this.heap[0];
        const last = this.heap.pop();

        if (this.heap.length) {
            this.heap[0] = last;
            let i = 0;

            while (true) {
                let left = 2 * i + 1;
                let right = 2 * i + 2;
                let smallest = i;

                if (
                    left < this.heap.length &&
                    this.heap[left] < this.heap[smallest]
                ) smallest = left;

                if (
                    right < this.heap.length &&
                    this.heap[right] < this.heap[smallest]
                ) smallest = right;

                if (smallest === i) break;

                [this.heap[i], this.heap[smallest]] =
                    [this.heap[smallest], this.heap[i]];

                i = smallest;
            }
        }

        return min;
    }

    size() {
        return this.heap.length;
    }
}

function connectSticks(sticks) {
    const heap = new MinHeap();

    for (const stick of sticks) {
        heap.push(stick);
    }

    let cost = 0;

    while (heap.size() > 1) {
        const a = heap.pop();
        const b = heap.pop();

        const sum = a + b;
        cost += sum;

        heap.push(sum);
    }

    return cost;
}

- greedy on reachability: Maintain the farthest position you can reach and expand your reachable range

- greedy on arrays: Make a locally optimal decision at every array position while maintaining some running state

function arrayGreedy(nums) {
    let state = /* initial state */;
    let result = /* initial result */;

    for (const num of nums) {
        state = /* update state */;

        result = /* update best answer */;
    }

    return result;
}

- greedy on graphs: prims, kruskal, dijkstra

# Trees

- Creating a tree node -

        class TreeNode {
            constructor(val, left = null, right = null) {
                this.val = val;
                this.left = left;
                this.right = right;
            }
        }

- Creating a tree -- 

        const root = new TreeNode(10);

        root.left = new TreeNode(5);
        root.right = new TreeNode(20);

        root.left.left = new TreeNode(2);
        root.left.right = new TreeNode(7);

This creates - 

        10
       /  \
      5    20
     / \
    2   7

- 4 Fundamental traversal patterns -- 

        DFS
        ├── Preorder
        ├── Inorder
        └── Postorder

        BFS
        └── Level Order

- DFS template -- 

    function dfs(root) {
        if (root === null) {
            return;
        }

        // Process current node

        dfs(root.left);
        dfs(root.right);
    }


- Preorder traversal -- root -> left -> right

    function preorder(root) {
        if (root === null) return;

        console.log(root.val);

        preorder(root.left);
        preorder(root.right);
    }


- Inorder traversal -- left -> root -> right (for a bst, this produces values in sorted order)

    function inorder(root) {
        if (root === null) return;

        inorder(root.left);

        console.log(root.val);

        inorder(root.right);
    }

- Postorder traversal -- left -> right -> root

    function postorder(root) {
        if (root === null) return;

        postorder(root.left);
        postorder(root.right);

        console.log(root.val);
    }

- Complexities 

Traversal - TC = O(n) & SC = O(height);             
space here is generally auxiliary(extra memory used by the algorithm, excluding the input tree itself); in the case of tree, it usually relates to the recursion stack/depth. thus SC = O(log n) for balanced tree, O(n) for skewed tree

- BFS --

- Level order traversal - goes level by level

    function levelOrder(root) {
        if (root === null) {
            return [];
        }

        const queue = [root];
        const result = [];

        let i = 0;

        while (i < queue.length) {
            const node = queue[i++];            // postfix increment operator follows a specific rule: use the current value right now for the operation
                                                // and increment it as a side effect afterward. thus node acquires value of queue[0] then i++ is performed
            result.push(node.val);              // thus root node is pushed first

            if (node.left) {
                queue.push(node.left);
            }

            if (node.right) {
                queue.push(node.right);
            }
        }

        return result;
    }

- Complexities 

Traversal - TC = O(n) & SC = O(w);      w = width


- Tree recursion patterns

- - Bottom-up recursion/Return something(eg. max/min depth, sum of nodes, number of nodes)

    function solve(node) {
        // 1. Base case
        if (!node) {
            return BASE_VALUE;
        }

        // 2. Ask children
        const left = solve(node.left);
        const right = solve(node.right);

        // 3. Combine their answers with current node
        const result = /* combine */;

        // 4. Return information to parent
        return result;
    }
    
    how the call stack works: it dives deep into the left side first(depends on sequence of function calls; in above code left is called first), pauses, handles the base cases, pops back up to check the right side of that subtree, finishes the node, and then finally moves to the root's right side. That is the exact definition of a Depth-First Search (DFS).

    About 1 + Math.max(left, right) - Math.max(0,0) only happens at the bottom: The 0 values only come into play when a node points to null (i.e., it has no children). Higher nodes use the results of their children: As the recursion climbs back up, the left and right variables hold the actual depths returned by the subtrees below them, not 0. for eg. [1,2,3,4,5] 2 receives 1 from its leaf node 4(1 + (0,0)) and thus node 2 = (1 + (1,0)) and root receives 1+2 = 3 from left subtree.

    - Do I Need a Helper?
    Ask yourself these two quick questions when looking at a new problem:

    Does the main function give me enough parameters?

    If it only gives you root, but you need to compare two things (like in Symmetric Tree) or track extra state (like a path sum or min/max), you usually need a helper function that takes extra arguments.

    Does the final output type match what recursion needs to calculate?

    If the problem wants a boolean at the very end, but your recursive steps need to crunch numbers (like heights, depths, or sums), you use a helper function to do the heavy math and let the main function wrap up the final boolean answer.

3 Steps for recursive tree problems - 
(1)base case, 
(2)decide the direction - Do I need to carry state down the tree, or collect answers from the bottom up?

    Carrying down (like Path Sum): You need an extra parameter in your helper function (like currSum). You update it right at the start of the function: currSum += node.val;

    Pulling up (like Same Tree / Max Depth): You don't need extra parameters. You just immediately dive into the children.

(3)What do I need from my left child and right child, and how do I glue their answers together?Do both need to be true? -> Use && (like Same Tree); Can either be true? -> Use || (like Path Sum); Do I need to find the max of both? -> Use Math.max()

- When you get stuck, don't ask "What's the solution?"

    Ask:

    "What should dfs(node) return to its parent?"

    eg. path sum -> dfs(node) → whether required sum exists below node?
        lca -> dfs(node) → whether target/LCA node found in subtree


- - Pass information downward / Top-down recursion

    function hasPathSum(root, targetSum) {
        if (root === null) {
            return false;
        }

        // Leaf node
        if (root.left === null && root.right === null) {
            return root.val === targetSum;
        }

        const remaining = targetSum - root.val;

        return (
            hasPathSum(root.left, remaining) ||
            hasPathSum(root.right, remaining)
        );
    }

- - Maintain an answer while traversing

    function maxValue(root) {
        let answer = -Infinity;

        function dfs(node) {
            if (node === null) {
                return;
            }

            answer = Math.max(answer, node.val);

            dfs(node.left);
            dfs(node.right);
        }

        dfs(root);

        return answer;
    }

- - Carry state along the path

    function maxPathSum(root) {
        let answer = -Infinity;

        function dfs(node, currentSum) {
            if (node === null) {
                return;
            }

            currentSum += node.val;

            // Leaf
            if (node.left === null && node.right === null) {
                answer = Math.max(answer, currentSum);
                return;
            }

            dfs(node.left, currentSum);
            dfs(node.right, currentSum);
        }

        dfs(root, 0);

        return answer;
    }

- - #BST

- Validate a bst

    function isValidBST(root) {
        function dfs(node, min, max) {
            if (node === null) {
                return true;
            }

            if (node.val <= min || node.val >= max) {
                return false;
            }

            return (
                dfs(node.left, min, node.val) &&
                dfs(node.right, node.val, max)
            );
        }

        return dfs(root, -Infinity, Infinity);
    }

- Search

    function searchBST(root, target) {
        if (root === null) {
            return null;
        }

        if (root.val === target) {
            return root;
        }

        if (target < root.val) {
            return searchBST(root.left, target);
        }

        return searchBST(root.right, target);
    }

- Insert

    function insert(root, val) {
        if (root === null) {
            return new TreeNode(val);
        }

        if (val < root.val) {
            root.left = insert(root.left, val);
        } else {
            root.right = insert(root.right, val);
        }

        return root;
    }

- Delete

    function deleteNode(root, key) {
        if (root === null) {
            return null;
        }

        if (key < root.val) {
            root.left = deleteNode(root.left, key);
        } else if (key > root.val) {                                // if has no children then simply remove
            root.right = deleteNode(root.right, key);
        } else {
            
            if (root.left === null) {                               // if has one child, then replace
                return root.right;
            }

            if (root.right === null) {
                return root.left;
            }

            
            let successor = root.right;                             // if has two children, find replacement(commonly smallest value in right subtree)

            while (successor.left !== null) {
                successor = successor.left;
            }

            root.val = successor.val;

            root.right = deleteNode(root.right, successor.val);
        }

        return root;
    }

- Complexities

For balanced BST

Search   O(log n)
Insert   O(log n)
Delete   O(log n)

For non-balanced(eg 1->2->3->4   )

Search = O(n)
Insert = O(n)
Delete = O(n)

- N-ary tree - binary tree has at most 2 children, while an N-ary tree can have any number of children.

you cant do dfs(node.children); // ❌ bcoz node.children is an array of nodes

instead we do 

for (const child of node.children) {
    dfs(child);
}

thus for DFS -- 

function dfs(node) {
    if (!node) return;

    for (const child of node.children) {
        dfs(child);
    }
}

for BFS -- 

while (queue.length > 0) {
    const node = queue.shift();

    for (const child of node.children) {
        queue.push(child);
    }
}



# Heaps

- tree like ds that helps efficiently access smallest(min-heap) or largest(max-heap) element

- Min Heap -- parent(not just root) <= children

        1
      /   \
     3     5
    / \
   7   4

- Max heap -- parent >= children

        9
      /   \
     7     8
    / \
   3   4

heap is not fully sorted. only the parent-child relation is guaranteed

- in sorted array, getting minimum is O(1) but insertion costs O(n); for min-heap, 

        Operation	    Complexity
        peek min/max	O(1)
        insert	        O(log n)
        remove min/max	O(log n)
        build heap	    O(n)

basic formulae -- 

parent = Math.floor((i - 1) / 2);
left   = 2 * i + 1;
right  = 2 * i + 2;

- fundamental operations -- 

1) bubble up - conducted immdtly after inserting new element; it works like ->

Place the new element at the last index of the array.

Compare its value with its parent using the formula parent = Math.floor((i - 1) / 2).

If the heap property is violated (e.g., in a Min-Heap, if the child is smaller than its parent), swap them.

Update index i to the parent's index and repeat the process until the heap property is restored or the element reaches the root (i = 0)

2) bubble down - conducted after extractg/removing root element; to fill the removed position, we place the last element of array to root's position then check for the validity of heap by starting the operation from root as follows -- 

Start at the root index (i = 0).

Find its children using left = 2 * i + 1 and right = 2 * i + 2.

Compare the current node with its children. In a Min-Heap, find the smaller of the two children.

If the current node violates the heap property (i.e., it is larger than that smaller child), swap them.

Update index i to the child's index and repeat the loop downward until the node is smaller than both children or becomes a leaf node


- Min heap template

        class MinHeap {
            constructor() {
                this.heap = [];
            }

            peek() {
                return this.heap[0];
            }

            size() {
                return this.heap.length;
            }

            push(value) {
                this.heap.push(value);
                this.bubbleUp();
            }

            pop() {
                if (this.heap.length === 0) return undefined;
                if (this.heap.length === 1) return this.heap.pop();

                const root = this.heap[0];                              // saves the root

                this.heap[0] = this.heap.pop();                         // overwriting 0th index by popped value
                this.bubbleDown();

                return root;                                            // returns 0th element which was earlier saved
            }

            bubbleUp() {
                let i = this.heap.length - 1;

                while (i > 0) {
                    const parent = Math.floor((i - 1) / 2);

                    if (this.heap[parent] <= this.heap[i]) break;

                    [this.heap[parent], this.heap[i]] = [this.heap[i], this.heap[parent]];

                    i = parent;
                }
            }

            bubbleDown() {
                let i = 0;
                const n = this.heap.length;

                while (true) {                          // cr8s an infinite loop which has to be stopped by adding a return or break
                    let smallest = i;                       // line in the loop

                    const left = 2 * i + 1;
                    const right = 2 * i + 2;

                    if (left < n && this.heap[left] < this.heap[smallest]) {
                        smallest = left;
                    }

                    if (right < n && this.heap[right] < this.heap[smallest]) {
                        smallest = right;
                    }

                    if (smallest === i) break;

                    [this.heap[i], this.heap[smallest]] = [this.heap[smallest], this.heap[i]];

                    i = smallest;
                }
            }
        }

- Heap with custom comparator

class Heap {
  constructor(compare) {
    this.heap = [];
    this.compare = compare;
  }

  size() {
    return this.heap.length;
  }

  peek() {
    return this.heap[0];
  }

  push(x) {
    this.heap.push(x);

    let i = this.heap.length - 1;

    while (i > 0) {
      const p = Math.floor((i - 1) / 2);

      if (this.compare(this.heap[p], this.heap[i]) <= 0) break;

      [this.heap[p], this.heap[i]] =
        [this.heap[i], this.heap[p]];

      i = p;
    }
  }

  pop() {
    if (!this.heap.length) return undefined;
    if (this.heap.length === 1) return this.heap.pop();

    const result = this.heap[0];

    this.heap[0] = this.heap.pop();

    let i = 0;

    while (true) {
      let best = i;
      const left = 2 * i + 1;
      const right = 2 * i + 2;

      if (
        left < this.heap.length &&
        this.compare(this.heap[left], this.heap[best]) < 0
      ) {
        best = left;
      }

      if (
        right < this.heap.length &&
        this.compare(this.heap[right], this.heap[best]) < 0
      ) {
        best = right;
      }

      if (best === i) break;

      [this.heap[i], this.heap[best]] =
        [this.heap[best], this.heap[i]];

      i = best;
    }

    return result;
  }
}

JavaScript's Array.prototype.sort((a, b) => a - b), the comparison function works like this:

If the result is negative, it means a should come before b.

If the result is positive, it means b should come before a.

In our Heap class, we use the compare function to decide when we need to swap elements.

Now we can simply -- 

const minHeap = new Heap((a, b) => a - b);

const maxHeap = new Heap((a, b) => b - a);

const pq = new Heap((a, b) => a.priority - b.priority);

const heap = new Heap((a, b) => a.distance - b.distance);

    heap.push({ node: "A", distance: 10 });
    heap.push({ node: "B", distance: 3 });
    heap.push({ node: "C", distance: 7 });

    console.log(heap.pop());
    // { node: "B", distance: 3 }

- bottom-up heap construction: uses O(N) space instead of O(n log n). this is bcoz the inner loop collectively performs O(n) work. for eg. a tree with 15 nodes, 8 leaf nodes dont perform any swap. their parents(4) may perform atmost 1 swap. their parents(2) may perform atmost 2 swaps and their parent(root) may perform atmost 3 swaps. thus 1*3 + 2*2 + 4*1 = 11 operations. which is lesser than the length of the array/tree. thus we can aggregate that each outer loop conducts only O(1) operation. thus O(n) of outer loop + O(n) collectively for inner loop makes the algorithm take O(N) time. 

class Solution {
    buildMinHeap(nums) {
        const n = nums.length

        const node = Math.floor(n/2)-1                  // gets last non-leaf node

        for(let i = node; i >= 0; i--){
            let current = i

            while(true){
                let smallest = current

                const left = 2 * current + 1
                const right = 2 * current + 2

                if(left < n && nums[left] < nums[smallest]){
                    smallest = left
                }

                if(right < n && nums[right] < nums[smallest]){
                    smallest = right
                }

                if(smallest === current) break

                [nums[smallest], nums[current]] = [nums[current], nums[smallest]]

                current = smallest
            }
        }
    }
}


- Top K elements

        const heap = new MinHeap();                                         // the minHeap class works in the background; thus push and pop also
                                                                            // implement bubble up and down operations
        for (const num of nums) {
        heap.push(num);

        if (heap.size() > k) {
            heap.pop();
        }
        }

        console.log(heap.heap); // k largest elements

- - Quickselect algo (solves top k type Qs in O(n) and O(1) rather than O(n log k) and O(k))

the algorithm works on the same principles as quicksort which picks a pivot and sorts both side recursively. quickselect is a optimized algo which sorts only one side, specifically the one which could potentially have our kth largest/smallest element. includes partitioning ops for each iteration as it helps eliminate a large portion of the array without sorting the entire array. After partitioning, we know exactly where the pivot belongs in the sorted array, even though the entire array is not sorted. dutch flag is preferred as it handles duplicates very well.

    function quickSelect(nums, k){
        let low = 0
        let high = nums.length-1

        while(low <= high){
            const [lt, gt] = partition(low, high)

            if(lt > k){
                high = lt - 1
            }else if(gt < k){
                low = gt + 1
            }else{
                return nums[k]
            }
        }
    }

    function partition(low, high){      // returns a range of lt, gt which indicates the sorted index of our pivot. range helps in duplicate handling
        const pivot = nums[low + Math.floor(Math.random() * (high-low+1))]      // avoids picking a bad sequence again and again

        let lt = low
        let mid = low
        let gt = high

        while(mid <= gt){
            if(nums[mid] < pivot){

                [nums[lt], nums[mid]] = [nums[mid], nums[lt]];

                lt++
                mid++

            }else if(nums[mid] > pivot){

                [nums[gt], nums[mid]] = [nums[mid], nums[gt]];

                gt--

            }else{
                mid++
            }
        }
        return [lt, gt]
    }

// kth smallest
function kthSmallest(nums, k) {
    return quickSelect(nums, k - 1);
}

// kth largest
function kthLargest(nums, k) {
    return quickSelect(nums, nums.length - k);
}


# Trie

- tree like ds used to store and search strings; useful for prefix-related operations like autocomplete, dictionary, search suggestions, etc

class TrieNode {
    constructor() {
        this.children = new Map();                      // can use array if characters are lowercase(new Array(26).fill(null)); map is convenient when
        this.isEnd = false;                             // char set isnt fixed and is cleaner and helps in O(1) lookups
    }
}

- basic template:

class TrieNode {
    constructor() {
        this.children = new Map();
        this.isEnd = false;
    }
}

class Trie {
    constructor() {
        this.root = new TrieNode();
    }

    insert(word) {
        let curr = this.root;

        for (const ch of word) {
            if (!curr.children.has(ch)) {
                curr.children.set(ch, new TrieNode());
            }

            curr = curr.children.get(ch);
        }

        curr.isEnd = true;
    }

    search(word) {
        let curr = this.root;

        for (const ch of word) {
            if (!curr.children.has(ch)) {
                return false;
            }

            curr = curr.children.get(ch);
        }

        return curr.isEnd;                              // if isEnd = false then even though the char exist. it doesnt exist as a word in the trie
    }

    startsWith(prefix) {
        let curr = this.root;

        for (const ch of prefix) {
            if (!curr.children.has(ch)) {
                return false;
            }

            curr = curr.children.get(ch);
        }

        return true;
    }

    delete(word) {
        if (!this.search(word)) {
            return false;
        }

        let curr = this.root;

        for (const ch of word) {
            curr = curr.children.get(ch);
        }

        curr.isEnd = false;                     // node aint physically removed. isEnd = false means the word is no longer registered

        return true;
    }
}

- Prefix count:

can store a counter at each node as per reqmts

class TrieNode {
    constructor() {
        this.children = new Map();
        this.prefixCount = 0;
        this.wordCount = 0;
    }
}

class Trie {
    constructor() {
        this.root = new TrieNode();
    }

    insert(word) {
        let curr = this.root;

        for (const ch of word) {
            if (!curr.children.has(ch)) {
                curr.children.set(ch, new TrieNode());
            }

            curr = curr.children.get(ch);
            curr.prefixCount++;
        }

        curr.wordCount++;
    }

    countWordsStartingWith(prefix) {
        let curr = this.root;

        for (const ch of prefix) {
            if (!curr.children.has(ch)) {
                return 0;
            }

            curr = curr.children.get(ch);
        }

        return curr.prefixCount;
    }

    countExactWord(word) {
        let curr = this.root;

        for (const ch of word) {
            if (!curr.children.has(ch)) {
                return 0;
            }

            curr = curr.children.get(ch);
        }

        return curr.wordCount;
    }
}

- Trie + DFS + backtracking

class TrieNode {
    constructor() {
        this.children = new Map();
        this.word = null;
    }
}

function findWords(board, words) {
    const root = new TrieNode();

    // Build trie
    for (const word of words) {
        let curr = root;

        for (const ch of word) {
            if (!curr.children.has(ch)) {
                curr.children.set(ch, new TrieNode());
            }

            curr = curr.children.get(ch);
        }

        curr.word = word;
    }

    const result = [];
    const rows = board.length;
    const cols = board[0].length;

    function dfs(r, c, node) {
        if (
            r < 0 ||
            r >= rows ||
            c < 0 ||
            c >= cols
        ) {
            return;
        }

        const ch = board[r][c];                     // undo                     this is the backtracking part

        if (!node.children.has(ch)) {               // pruning
            return;
        }

        const next = node.children.get(ch);         // explore

        if (next.word !== null) {
            result.push(next.word);
            next.word = null;
        }

        board[r][c] = '#';                          // mark

        dfs(r + 1, c, next);
        dfs(r - 1, c, next);
        dfs(r, c + 1, next);
        dfs(r, c - 1, next);

        board[r][c] = ch;
    }

    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            dfs(r, c, root);
        }
    }

    return result;
}

# Graphs

- graphs look like trees when you first see them, but the code must account for something trees usually don't have: a node can be reached through multiple paths, and cycles can bring you back to a node you've already seen
q
    grid = [                            // referred as adjacency matrix; 1 represents an edge exists b/w them
    [1, 1, 0],                          // ez but consumes v^2 space thus adjacency list is preferred
    [1, 0, 0],
    [0, 0, 1]
    ]

- DFS

function dfs(node, graph, visited) {            // adjacency lists. undirected graphs
    // Already visited?
    if (visited.has(node)) {                    // to avoid infinite loop in a cyclical graph. could use an arr if constraints allow
        return;                                 // backtracks
    }

    // Mark current node as visited
    visited.add(node);

    // Do something with node
    console.log(node);

    // Visit neighbors
    for (const neighbor of graph[node]) {
        dfs(neighbor, graph, visited);
    }
}


const edges = [[1, 2], [1, 3], [2, 3]];

// Build adjacency list (undirected graph)                         // from i/p of an array of edges
const adj = {};

for (let [u, v] of edges) {
    if (!adj[u]) adj[u] = [];
    if (!adj[v]) adj[v] = [];

    adj[u].push(v);
    adj[v].push(u);
}

const visited = {};
dfs(1, adj, visited);

// Build adjacency list (directed graph)
const adj = Array.from({ length: n }, () => []);

for (const [u, v] of edges) {
    adj[u].push(v);                     // Directed edge: u → v
}


function dfs(grid, row, col, visited) {         // DFS on 2d grid
    const rows = grid.length;
    const cols = grid[0].length;

    // 1. Check boundaries
    if (
        row < 0 ||
        col < 0 ||
        row >= rows ||
        col >= cols
    ) {
        return;
    }

    // 2. Check if already visited
    if (visited[row][col]) {
        return;
    }

    // 3. Check if the cell is not traversable
    if (grid[row][col] === 0) {
        return;
    }

    // 4. Mark visited
    visited[row][col] = true;

    // 5. Explore all four neighbors
    const directions = [
        [-1, 0],
        [1, 0],
        [0, -1],
        [0, 1]
    ];

    for (const [dr, dc] of directions) {
        dfs(grid, row + dr, col + dc, visited);
    }
}

function dfs(graph, start, visited, result) {           // adjacency matrix
    visited[start] = true;
    result.push(start);

    for (let neighbor = 0; neighbor < graph.length; neighbor++) {
        if (graph[start][neighbor] === 1 &&
            !visited[neighbor]) {
            dfs(graph, neighbor, visited, result);
        }
    }
}

const visited = Array(graph.length).fill(false);
const result = [];

dfs(graph, 0, visited, result);


- BFS                                   // commonly used for shortest path in unweighted graphs

function bfs(start, graph) {                // adjacency list
    const queue = [start];                          
    const visited = new Set([start]);

    let head = 0;

    while (head < queue.length) {
        const node = queue[head++];

        // Process node
        console.log(node);

        for (const neighbor of graph[node]) {
            if (visited.has(neighbor)) {
                continue;
            }

            visited.add(neighbor);
            queue.push(neighbor);
        }
    }
}

function bfs(graph, start) {                    // adjacency matrix
    const n = graph.length;
    const visited = Array(n).fill(false);
    const queue = [];
    const result = [];
    let head = 0;

    queue.push(start);
    visited[start] = true;

    while (head < queue.length) {
        const node = queue[head++];

        result.push(node);

        for (let neighbor = 0; neighbor < n; neighbor++) {
            if (graph[node][neighbor] === 1 &&
                !visited[neighbor]) {

                visited[neighbor] = true;
                queue.push(neighbor);
            }
        }
    }

    return result;
}

function bfs(grid, startRow, startCol) {
    const rows = grid.length;                   // 2d grids
    const cols = grid[0].length;

    const directions = [
        [-1, 0],
        [1, 0],
        [0, -1],
        [0, 1]
    ];

    const visited = Array.from(
        { length: rows },
        () => Array(cols).fill(false)
    );

    const queue = [[startRow, startCol]];
    let head = 0;

    visited[startRow][startCol] = true;

    while (head < queue.length) {
        const [row, col] = queue[head++];

        // Process the current cell here.

        for (const [dr, dc] of directions) {
            const nr = row + dr;
            const nc = col + dc;

            // 1. Check boundaries
            if (
                nr < 0 ||
                nc < 0 ||
                nr >= rows ||
                nc >= cols
            ) {
                continue;
            }

            // 2. Check visited
            if (visited[nr][nc]) {
                continue;
            }

            // 3. Check traversability
            if (grid[nr][nc] === 0) {
                continue;
            }

            // 4. Mark and enqueue
            visited[nr][nc] = true;
            queue.push([nr, nc]);
        }
    }
}

- shortest path

function shortestPath(start, graph) {
    const queue = [start];
    const visited = new Set([start]);

    let head = 0;
    let distance = 0;

    while (head < queue.length) {
        const levelSize = queue.length - head;

        for (let i = 0; i < levelSize; i++) {
            const node = queue[head++];

            if (node === target) {
                return distance;
            }

            for (const neighbor of graph[node]) {
                if (visited.has(neighbor)) {
                    continue;
                }

                visited.add(neighbor);
                queue.push(neighbor);
            }
        }

        distance++;
    }

    return -1;
}

- multisource bfs(start processing from multiple starting nodes instead of just one): source is the region/cells from which our answer is already known. eg. rotten oranges or 0 in 01 matrix(since 0's answer is always 0)

function multiSourceBFS(grid) {
    const m = grid.length;
    const n = grid[0].length;

    const dist = Array.from(
        { length: m },
        () => Array(n).fill(-1)
    );

    const queue = [];

    // 1. Add all source cells
    for (let r = 0; r < m; r++) {
        for (let c = 0; c < n; c++) {
            if (/* is a source */) {
                dist[r][c] = 0;
                queue.push([r, c]);
            }
        }
    }

    const directions = [
        [-1, 0], [1, 0],
        [0, -1], [0, 1]
    ];

    // 2. BFS
    let head = 0;

    while (head < queue.length) {
        const [r, c] = queue[head++];

        for (const [dr, dc] of directions) {
            const nr = r + dr;
            const nc = c + dc;

            // 3. Bounds check
            if (
                nr < 0 || nr >= m ||
                nc < 0 || nc >= n
            ) continue;

            // 4. Skip visited cells
            if (dist[nr][nc] !== -1) continue;

            // 5. Update and enqueue
            dist[nr][nc] = dist[r][c] + 1;
            queue.push([nr, nc]);
        }
    }

    return dist;
}

- count components

function countComponents(graph) {
    const visited = new Set();
    let count = 0;

    for (let node = 0; node < graph.length; node++) {
        if (visited.has(node)) {
            continue;
        }

        count++;

        dfs(node, graph, visited);
    }

    return count;
}

function dfs(node, graph, visited) {
    visited.add(node);

    for (const neighbor of graph[node]) {
        if (!visited.has(neighbor)) {
            dfs(neighbor, graph, visited);
        }
    }
}

Both usually take O(V+E) time and O(V) auxiliary space for an adjacency-list graph


- bidirectional search - search simultaneously from the source and the destination until the two searches meet

function bidirectionalBFS(graph, start, target) {           // this template is used to get shortest distance rather than the actual path
    // Same start and target: zero edges needed             // while this pattern is more repetitive, path pattern is required for xtrm hard problems
    if (start === target) return 0;                         // like word ladder-II which requires a diff template

    // Frontiers: nodes at the current BFS layer
    let frontA = new Set([start]);
    let frontB = new Set([target]);

    // Distance from each search's own starting node
    let distA = new Map([[start, 0]]);
    let distB = new Map([[target, 0]]);

    while (frontA.size > 0 && frontB.size > 0) {
        // Always expand the smaller frontier
        if (frontA.size > frontB.size) {
            [frontA, frontB] = [frontB, frontA];
            [distA, distB] = [distB, distA];
        }

        const nextFront = new Set();        // holds the next bfs layer for side we're currently expanding

        // Expand one complete BFS layer
        for (const node of frontA) {
            for (const neighbor of graph.get(node) ?? []) {
                // The searches have connected
                if (distB.has(neighbor)) {
                    return distA.get(node) + 1 + distB.get(neighbor);
                }

                // Don't revisit nodes on this side
                if (!distA.has(neighbor)) {
                    distA.set(neighbor, distA.get(node) + 1);
                    nextFront.add(neighbor);
                }
            }
        }

        // Move to the next layer
        frontA = nextFront;
    }

    return -1; // No path exists
}


- Topological sort(Kahn's algorithm)

    function topologicalSort(n, edges) {
    const graph = Array.from({ length: n }, () => []);
    const indegree = Array(n).fill(0);

    // edges = [[u, v], ...], meaning u -> v
    for (const [u, v] of edges) {
        graph[u].push(v);
        indegree[v]++;                                  // counts no of incoming edges to v
    }

    const queue = [];

    for (let i = 0; i < n; i++) {
        if (indegree[i] === 0) queue.push(i);           // vertices with indegree zero have no remaining prerequisites
    }

    const order = [];
    let head = 0;

    while (head < queue.length) {
        const u = queue[head++];                        // remove one node from queue and process its outgoing edges
        order.push(u);

        for (const v of graph[u]) {
        indegree[v]--;                                // each processed edge decreases its destination's indegree

        if (indegree[v] === 0) {
            queue.push(v);
        }
        }
    }

    // A cycle exists if some vertices remain.
    if (order.length !== n) return [];

    return order;                                     // tc = O(V+E) ; sc = O(V+E)
    }

- DSU

    let n = accounts.length

    let parent = Array.from(
        { length: n},
        (_,i) => i
    )

    let size = Array(n).fill(1)

    function find(x){
        if(parent[x] !== x){
            parent[x] = find(parent[x])
        }
        return parent[x]
    }

    function union(x,y){
        let rootX = find(x)
        let rootY = find(y)

        if(rootX === rootY) return false

        if(size[rootX] < size[rootY]){
            [rootX, rootY] = [rootY, rootX]
        }

        parent[rootY] = rootX

        size[rootX] += size[rootY]

        return true
    }

- Dijkstra

    function dijkstra(graph, source) {
        const n = graph.length;
        const dist = Array(n).fill(Infinity);

        const heap = new MinHeap();

        dist[source] = 0;
        heap.push([0, source]); // [distance, node]

        while (!heap.isEmpty()) {
            const [distance, node] = heap.pop();

            // Ignore outdated entries.
            if (distance > dist[node]) continue;

            for (const [neighbor, weight] of graph[node]) {
                const newDist = distance + weight;

                if (newDist < dist[neighbor]) {
                    dist[neighbor] = newDist;
                    heap.push([newDist, neighbor]);
                }
            }
        }

        return dist;
    }

- bellman ford

    function bellmanFord(n, edges, source) {
        const dist = Array(n).fill(Infinity);
        dist[source] = 0;

        // Relax all edges up to n - 1 times.
        for (let i = 0; i < n - 1; i++) {       // iterates thru each node; works where i/p edge are not in ordered manner
            let changed = false;

            for (const [u, v, weight] of edges) {
                // Cannot travel from an unreachable node.
                if (dist[u] === Infinity) continue;

                const newDist = dist[u] + weight;

                if (newDist < dist[v]) {
                    dist[v] = newDist;
                    changed = true;
                }
            }

            // No improvement means we're done.
            if (!changed) break;
        }

        // Detect a reachable negative-weight cycle.        // its an issue bcoz can keep travellg around cycle forever making path smaller with
        for (const [u, v, weight] of edges) {               // each iteration. thus theres no finite shortest to the affected nodes
            if (dist[u] === Infinity) continue;

            if (dist[u] + weight < dist[v]) {
                return null;
            }
        }

        return dist;
    }


- 0-1 BFS

    class Deque {
        constructor() {
            this.items = [];
            this.head = 0;
            this.tail = 0;
        }

        isEmpty() {
            return this.head === this.tail;
        }

        pushFront(value) {
            this.items[--this.head] = value;
        }

        pushBack(value) {
            this.items[this.tail++] = value;
        }

        popFront() {
            if (this.isEmpty()) return undefined;

            const value = this.items[this.head];
            delete this.items[this.head++];
            return value;
        }
    }

    function zeroOneBFS(graph, source) {
        const n = graph.length;
        const dist = Array(n).fill(Infinity);
        const deque = new Deque();

        dist[source] = 0;
        deque.pushBack(source);

        while (!deque.isEmpty()) {
            const node = deque.popFront();

            for (const [neighbor, weight] of graph[node]) {
                const newDist = dist[node] + weight;

                if (newDist >= dist[neighbor]) continue;

                dist[neighbor] = newDist;

                if (weight === 0) {
                    deque.pushFront(neighbor);
                } else {
                    deque.pushBack(neighbor);
                }
            }
        }

        return dist;
    }

- MST refers to the subset of edges in a connected,weighted,undirected graph that connects all vertices together w/o any cycles while keeping sum of edges as small as possible; if all edge weights in the graph are unique, the MST is one-of-a-kind; if weights repeat, multiple valid MSTs may exist

- - Prims


    class MinHeap {
        constructor() {
            this.heap = [];
        }

        push(item) {
            const h = this.heap;
            h.push(item);

            let i = h.length - 1;

            while (i > 0) {
                const p = Math.floor((i - 1) / 2);

                if (h[p][0] <= h[i][0]) break;

                [h[p], h[i]] = [h[i], h[p]];
                i = p;
            }
        }

        pop() {
            const h = this.heap;
            if (h.length === 0) return null;

            const result = h[0];
            const last = h.pop();

            if (h.length > 0) {
                h[0] = last;
                let i = 0;

                while (true) {
                    let smallest = i;
                    const left = 2 * i + 1;
                    const right = 2 * i + 2;

                    if (
                        left < h.length &&
                        h[left][0] < h[smallest][0]
                    ) smallest = left;

                    if (
                        right < h.length &&
                        h[right][0] < h[smallest][0]
                    ) smallest = right;

                    if (smallest === i) break;

                    [h[i], h[smallest]] =
                        [h[smallest], h[i]];

                    i = smallest;
                }
            }

            return result;
        }

        get size() {
            return this.heap.length;
        }
    }

    function primHeap(graph) {
        const n = graph.length;
        if (n === 0) return 0;

        const visited = new Array(n).fill(false);
        const pq = new MinHeap();

        // [edgeWeight, vertex]
        pq.push([0, 0]);

        let totalCost = 0;
        let verticesUsed = 0;

        while (pq.size > 0) {
            const [weight, u] = pq.pop();

            if (visited[u]) continue;

            visited[u] = true;
            totalCost += weight;
            verticesUsed++;

            for (const [v, edgeWeight] of graph[u]) {
                if (!visited[v]) {
                    pq.push([edgeWeight, v]);
                }
            }
        }

        // If not every vertex was reached, no spanning tree exists
        return verticesUsed === n ? totalCost : -1;
    }

- - Kruskal 

    function kruskal(n, edges) {
        // Sort edges by ascending weight
        edges.sort((a, b) => a[2] - b[2]);              // input is an edge list: [u, v, weight]

        const dsu = new DSU(n);                         // unlike prim, kruskal uses dsu

        let totalCost = 0;
        let edgesUsed = 0;

        for (const [u, v, weight] of edges) {
            // Only accept edges joining different components
            if (dsu.union(u, v)) {
                totalCost += weight;
                edgesUsed++;

                // A spanning tree has exactly n - 1 edges
                if (edgesUsed === n - 1) {
                    return totalCost;
                }
            }
        }

        // Not enough edges were accepted: graph is disconnected
        return n <= 1 || edgesUsed === n - 1
            ? totalCost
            : -1;
    }


- Floyd warshall

    function floydWarshall(n, edges) {
    // Step 1: Initialize distance matrix
    const dist = Array.from(
        { length: n },
        () => Array(n).fill(Infinity)
    );

    // Distance from each node to itself is 0
    for (let i = 0; i < n; i++) {
        dist[i][i] = 0;
    }

    // Step 2: Build initial distances from edges
    for (const [u, v, weight] of edges) {
        dist[u][v] = Math.min(dist[u][v], weight);

        // For an undirected graph, also add:
        // dist[v][u] = Math.min(dist[v][u], weight);
    }

    // Step 3: Floyd-Warshall algorithm
    for (let k = 0; k < n; k++) {
        for (let i = 0; i < n; i++) {
        for (let j = 0; j < n; j++) {
            if (
            dist[i][k] === Infinity ||
            dist[k][j] === Infinity
            ) {
            continue;
            }

            dist[i][j] = Math.min(
            dist[i][j],
            dist[i][k] + dist[k][j]
            );
        }
        }
    }

    // Step 4: Return all-pairs shortest distances
    return dist;
    }

    // Example: directed graph
    const n = 4;
    const edges = [
    [0, 1, 3],
    [1, 2, 1],
    [1, 3, 4],
    [2, 3, 1]
    ];


# DP

- two approaches:
1) Memoization - top-bottom approach; call the main f(n) which gets recursively broken down into smaller subproblems but we cache the answers of recursive calls and reuse them to make answer efficient from 2^n into polynomial time

    function solve(input) {
    const memo = new Map();

    function dp(state) {
        // 1. Base case
        if (/* base condition */) {
        return /* base answer */;
        }

        // 2. Cache lookup
        if (memo.has(state)) {
        return memo.get(state);
        }

        // 3. Recurrence / choices
        const result = /* combine smaller states */;

        // 4. Cache result
        memo.set(state, result);
        return result;
    }

    return dp(/* initial state */);
    }

2) tabulation - bottom-up approach; starts from smaller subproblems/base cases and builds its way to the top; no recursion involved rather is based on mathematical formulaes

    function solve(n) {
    const dp = Array(n + 1).fill(0);

    // Base cases
    dp[0] = /* answer for state 0 */;

    for (let i = 1; i <= n; i++) {
        // Recurrence
        dp[i] = /* use earlier dp states */;
    }

    return dp[n];
    }

- Steps to solve DP problems: define state(what is dp[i] supposed to store) -> find the choices/dcsn to make at the current state -> derive recurrence logic -> set base cases; 

- Grid DP(find paths/ways/min-max_cost)


    function gridDP(rows, cols) {
        // 1. Create the DP table
        const dp = Array.from(                      // dp[i][j] refers to the number of ways to reach cell (i, j) if we're looking for no of paths
            { length: rows },
            () => Array(cols).fill(0)
        );

        // 2. Base case
        dp[0][0] = 1;

        // 3. Fill the table
        for (let i = 0; i < rows; i++) {
            for (let j = 0; j < cols; j++) {
                if (i === 0 && j === 0) continue;

                const fromTop = i > 0 ? dp[i - 1][j] : 0;
                const fromLeft = j > 0 ? dp[i][j - 1] : 0;

                dp[i][j] = fromTop + fromLeft;
            }
        }

        // 4. Return the destination
        return dp[rows - 1][cols - 1];
    }

    console.log(gridDP(3, 3)); // 6


- String DP


    function solve(s1, s2) {
        const m = s1.length;
        const n = s2.length;

        // 1. Create the DP table
        const dp = Array.from(
            { length: m + 1 },
            () => Array(n + 1).fill(0)
        );

        // 2. Initialize base cases
        for (let i = 0; i <= m; i++) {
            dp[i][0] = 0;
        }

        for (let j = 0; j <= n; j++) {
            dp[0][j] = 0;
        }

        // 3. Fill the DP table
        for (let i = 1; i <= m; i++) {
            for (let j = 1; j <= n; j++) {

                if (s1[i - 1] === s2[j - 1]) {
                    // Characters match
                    dp[i][j] = /* match rule */;
                } else {
                    // Characters do not match
                    dp[i][j] = /* mismatch rule */;
                }
            }
        }

        // 4. Return the answer
        return dp[m][n];
    }

- Knapsack


    function knapsack(weights, values, capacity) {
        const n = weights.length;

        // dp[i][w] = best value using first i items
        // with capacity w
        const dp = Array.from(
            { length: n + 1 },
            () => Array(capacity + 1).fill(0)
        );

        for (let i = 1; i <= n; i++) {
            const weight = weights[i - 1];
            const value = values[i - 1];

            for (let w = 0; w <= capacity; w++) {
                // Choice 1: Skip this item
                dp[i][w] = dp[i - 1][w];

                // Choice 2: Take this item, if it fits
                if (weight <= w) {
                    dp[i][w] = Math.max(
                        dp[i][w],
                        value + dp[i - 1][w - weight]
                    );
                }
            }
        }

        return dp[n][capacity];
    }

    const weights = [1, 3, 4];
    const values = [10, 40, 50];

    console.log(knapsack(weights, values, 4)); // 50

- optimized version of above(do this after performg 2d in interviews)

    function knapsack(weights, values, capacity) {
        const dp = Array(capacity + 1).fill(0);

        for (let i = 0; i < weights.length; i++) {
            const weight = weights[i];
            const value = values[i];

            // Move backward for 0/1 Knapsack where each item cannot be reused; can iterate fwd if reuse permitted
            for (let w = capacity; w >= weight; w--) {
                dp[w] = Math.max(
                    dp[w],
                    value + dp[w - weight]
                );
            }
        }

        return dp[capacity];
    }

    console.log(knapsack([1, 3, 4], [10, 40, 50], 4)); // 50

When to use 0/1? given a collection of items, given a target, each item be used only once

# Bit manipulation

Operator        Name                    What it does 
&               AND                 Bit is 1 only if both bits are 1 
\|              OR                  Bit is 1 if either bit is 1 
^               XOR                 Bit is 1 if the two bits differ 
~               NOT                 Flips every bit << Left shift Shifts bits to the left 
>>          Signed right shift      Shifts right, preserving the sign bit 
>>>         Unsigned right shift    Shifts right, filling with zeros

- bit tricks

    Goal                            Expression                      Explanation 
Check odd number                n & 1                       Last bit is 1 for odd integers 
Check even number               (n & 1) === 0               Last bit is 0 for even integers 
Get bit at position i           (n >>> i) & 1               Isolates the bit 
Set bit at position i           n \| (1 << i)               Turns the bit on 
Clear bit at position i         n & ~(1 << i)               Turns the bit off 
Toggle bit at position i        n ^ (1 << i)                Flips the bit 
Clear lowest set bit            n & (n - 1)                 Removes the rightmost 1 
Isolate lowest set bit          n & -n                      Keeps only the rightmost 1 
Multiply by 2^k                 n << k                      For suitable small integers 
Divide by 2^k                   n >> k                      Signed integer division, rounded toward negative infinity

- XOR properties:

• Identity: X ^ 0 = X; XORing any number with 0 leaves it unchanged. 
• Self-Inverse (Cancellation): X ^ X = 0; XORing a number by itself completely wipes it out. 
• Commutative: A ^ B = B ^ A 
• Associative: (A ^ B) ^ C = A ^ (B ^ C); order does not matter. You can group and move numbers around however you like

- If we xor 4 and 2, we get 6 but XOR isnt always addition; acts as addition only when A AND(logic operator) B = 0(meaning they share no common 1 bits)

- Practice problems:

1) XOR 

https://leetcode.com/problems/single-number/description/
https://leetcode.com/problems/missing-number/description/
https://leetcode.com/problems/find-the-difference/description/

2) rightmost set bit masking pattern

https://leetcode.com/problems/number-of-1-bits/description/
https://leetcode.com/problems/power-of-two/description/
https://leetcode.com/problems/counting-bits/description/

3) bitmask/bit shifting iteration pattern

https://leetcode.com/problems/reverse-bits/description/
https://leetcode.com/problems/subsets/description/
https://leetcode.com/problems/sum-of-two-integers/description/


