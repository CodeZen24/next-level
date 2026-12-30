# next-level


## Mission 1 - Module 2 (JavaScript Data & Array Notes)

### 📌 JavaScript `Map` vs Plain Objects (`VO1`)

**What it means:**
`Map` is a key-value collection where **any data type** (even objects, arrays, or functions) can be a key, like a locker room where you can label lockers with real objects instead of only text stickers.

- **Pro:** Preserves insertion order, tracks `.size` directly, and allows objects as keys without overwriting them
- **Gotcha:** Plain objects `{}` convert every key to a string, so two different object keys both become `"[object Object]"` and overwrite each other

**Example:**
```js
const course1 = { name: "Programming Hero" };
const course2 = { name: "Next Level Web Development" };

// Map safely keeps both objects as separate keys
const map = new Map([
  [course1, "Level1"],
  [course2, "Level2"],
]);

console.log(map.get(course1)); // "Level1"
console.log(map.size);         // 2
```

💡 **Rule of thumb:** Use a plain object `{}` for simple JSON/string-keyed records; use `Map` when keys are non-strings, change often, or need guaranteed order and `.size`.

---

### 📌 Method Chaining Pipeline (`VO2`)

**What it means:**
Connects multiple array methods one after another (`.filter().sort().slice().map()`) so data flows through each step like a factory assembly line.

- **Pro:** Reads cleanly from top to bottom without cluttering your code with temporary variables
- **Gotcha:** Remember `.sort()` mutates the array it runs on, though placing `.filter()` before `.sort()` already creates a fresh array first

**Example:**
```js
const topElectronicProducts = rawApiData
  .filter((item) => item.category === "Electronics") // 1. Keep only Electronics
  .sort((a, b) => b.rating - a.rating)               // 2. Highest rating first
  .slice(0, 3)                                       // 3. Take top 3
  .map((item) => ({ name: item.productName }));      // 4. Reshape output
```

💡 **Rule of thumb:** Put `.filter()` as early as possible in a chain so `.sort()` and `.map()` do less work on fewer items.

---

### 📌 In-Place Sorting (`VO3`)

**What it means:**
Sorting items **directly inside the original array** instead of creating a new one, like rearranging books on the *same* shelf instead of moving them to a second shelf.

- **Pro:** Saves memory (no extra copy needed)
- **Gotcha:** It **mutates (changes) the original array**

**Example (`.sort()` is in-place):**
```js
const nums = [40, 100, 1, 5];
const sorted = nums.sort((a, b) => a - b);

console.log(sorted); // [1, 5, 40, 100]
console.log(nums);   // [1, 5, 40, 100] ⚠️ original changed too!
```

**How to sort WITHOUT changing the original:**
```js
// Modern JS (ES2023+)
const safeSorted = nums.toSorted((a, b) => a - b);

// Or make a copy first with spread
const safeSorted2 = [...nums].sort((a, b) => a - b);
```

💡 **Rule of thumb:** Use `.sort()` when mutating is fine; use `.toSorted()` or `[...arr].sort()` when you need to keep the original data intact (like in React state).

---

### 📌 String Sorting with `localeCompare()` (`VO3`)

**What it means:**
Sorts text in **real dictionary order** instead of raw character codes, so `"apple"` properly comes before `"Banana"`.

- **Pro:** Handles case differences and accented characters accurately
- **Gotcha:** Plain `.sort()` places **all uppercase letters before lowercase** (`"Zebra"` before `"apple"`)

**Example:**
```js
const fruits = ["Banana", "apple", "Cherry", "date"];

// Avoid: plain sort puts uppercase first
fruits.sort(); // ["Banana", "Cherry", "apple", "date"]

// Recommended: A -> Z dictionary order
fruits.sort((a, b) => a.localeCompare(b)); // ["apple", "Banana", "Cherry", "date"]

// Reverse: Z -> A (without mutating original)
const rev = fruits.toSorted((a, b) => b.localeCompare(a));
```

💡 **Rule of thumb:** Always use `a.localeCompare(b)` when sorting strings, and swap to `b.localeCompare(a)` for reverse order.

---

### 📌 Flattening Arrays with `.flat()` & Removing Duplicates (`VO3`)

**What it means:**
`.flat()` unpacks nested arrays (arrays inside arrays) into a single clean list, like opening boxes inside boxes and laying everything out on one table.

- **Pro:** Returns a **new array** without mutating the original, and `.flat(Infinity)` handles any nesting depth
- **Gotcha:** Calling `.flat()` with no argument only flattens **1 level deep** by default

**Example:**
```js
// 1. Flattening deeply nested arrays
const arr = [1, 2, 3, [4, 5, [6, 7]]];
const flatArr = arr.flat(Infinity);
console.log(flatArr); // [1, 2, 3, 4, 5, 6, 7]

// 2. Real-world combo: flatten + remove duplicates
const tagsFromPosts = [
  ["javascript", "react", "css"],
  ["node", "express"],
  ["css", "html", "react"],
];

const uniqueTags = [...new Set(tagsFromPosts.flat())];
console.log(uniqueTags); // ["javascript", "react", "css", "node", "express", "html"]
```

💡 **Rule of thumb:** Use `.flat()` for 1 level, `.flat(Infinity)` when depth is unknown, and `[...new Set(arr.flat())]` whenever you need one clean list of unique items.

---

### 📌 Checking Conditions with `.some()` (`VO4`)

**What it means:**
Checks if **at least one item** in an array passes a test and returns `true` or `false`, like checking a group of keys to see if *any* one of them unlocks the door.

- **Pro:** Stops searching the moment it finds the first match (fast and efficient)
- **Gotcha:** Always returns `false` on an empty array `[]`, and only tells you *whether* a match exists (not which item matched)

**Example:**
```js
// 1. Check if at least one number is even
const numbers = [1, 2, 3, 7, 5];
const hasEvenNumber = numbers.some((num) => num % 2 === 0);
console.log(hasEvenNumber); // true (stops right at 2)

// 2. Real-world use case: role-based access check
const currentUserRoles = ["user", "editor", "admin"];
const featureAccessRoles = ["admin", "manager"];

const canAccess = currentUserRoles.some((role) =>
  featureAccessRoles.includes(role)
);
console.log(canAccess); // true ("admin" matches)
```

💡 **Rule of thumb:** Use `.some()` when **at least one** item needs to pass (OR logic); use `.every()` when **all** items must pass (AND logic).

---

### 📌 Creating Arrays with `Array.from()` (`VO4`)

**What it means:**
Creates a **new array** from anything array-like (a string, a `Set`, or `{ length: N }`) and optionally fills or transforms each slot in one step, like stamping out empty boxes and filling each one on an assembly line.

- **Pro:** Combines array creation and `.map()` into a single clean call (great for generating number ranges or dummy lists)
- **Gotcha:** Passing `{ length: N }` starts every slot as `undefined`, so use `(_, i)` to compute values from the index `i`

**Example:**
```js
// 1. Convert + transform in one step
const squares = Array.from([1, 2, 3], (val) => val * val);
console.log(squares); // [1, 4, 9]

// 2. Generate a number range (start to stop, exclusive)
const range = (start, stop, step = 1) =>
  Array.from(
    { length: Math.ceil((stop - start) / step) },
    (_, i) => start + i * step
  );

console.log(range(0, 11, 1)); // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

💡 **Rule of thumb:** Use `Array.from({ length: N }, (_, i) => ...)` whenever you need to generate a sequence (pagination pages, star ratings, number ranges) without writing a manual `for` loop.

---

### 📌 Array `.reduce()` (`VO5`)

**What it means:**
`.reduce()` walks through an array one item at a time and combines everything into **a single value** (a number, object, or new array), like keeping a running total on a sticky note at a grocery checkout.

- **Syntax:** `arr.reduce((accumulator, currentItem) => updatedAccumulator, initialValue)`
- **Pro:** Handles totals, averages, grouping, and finding max/min cleanly without mutating the original array
- **Gotcha:** Forgetting to `return` the accumulator gives `undefined` on the next step, and skipping `initialValue` can crash on empty arrays

**Example:**
```js
// 1. Sum a cart subtotal (start accumulator at 0)
const cartItems = [
  { name: "Laptop Bag", price: 1500, quantity: 1 },
  { name: "USB-C Cable", price: 350, quantity: 2 },
  { name: "Kurta", price: 2200, quantity: 1 },
];

const subtotal = cartItems.reduce(
  (acc, item) => acc + item.price * item.quantity,
  0
);
console.log(subtotal); // 4400

// 2. Find the best scorer (start accumulator at players[0])
const players = [
  { name: "Jamal Bhuyan", score: 88 },
  { name: "Rakib Hossain", score: 95 },
  { name: "Topu Barman", score: 91 },
];

const bestScorer = players.reduce(
  (best, player) => (best.score > player.score ? best : player),
  players[0]
);
console.log(bestScorer); // { name: "Rakib Hossain", score: 95 }
```

💡 **Rule of thumb:** Use `.reduce()` whenever you want to shrink an **array of many items** down into **one final result**, and always pass an `initialValue`.

---

### 📌 Lookup Table with `.reduce()` & Big O (`VO6`)

**What it means:**
Converts an array of objects into an object indexed by unique ID, like adding labeled tabs to a notebook so you can jump straight to `"p-103"` instead of flipping through every page.

- **Pro:** Turns repeated slow searches into instant lookups
- **Gotcha:** Keys must be **unique** (duplicate IDs overwrite earlier items), and `for...in` loops over the **keys** (`"p-101"`), not the full objects

**Big O Comparison:**
- `postsArray.find(...)` -> **`O(n)` per search** (checks items one by one; 10,000 items = up to 10,000 steps every time)
- Building `lookupTable` -> **`O(n)` once** (1 pass to index) + **`O(n)` space** (extra memory for the object)
- `lookupTable["p-103"]` -> **`O(1)` per search** (instant 1-step jump, whether you have 10 or 1,000,000 items)

**Example:**
```js
const postsArray = [
  { id: "p-101", title: "Intro to SQL", author: "Alex" },
  { id: "p-102", title: "Data Structures in JS", author: "Beth" },
  { id: "p-103", title: "Understanding Reduce", author: "Chris" },
];

// Build lookup table: O(n) one-time cost
const lookupTable = postsArray.reduce((table, post) => {
  table[post.id] = post;
  return table;
}, {});

// Slow way: O(n) every time
// const post = postsArray.find((p) => p.id === "p-103");

// Fast way: O(1) instant direct access
const post = lookupTable["p-103"];
console.log(post.title); // "Understanding Reduce"

// Loop through keys and values
for (const id in lookupTable) {
  console.log(id, lookupTable[id].title);
}
```

💡 **Rule of thumb:** Searching once? `.find()` (`O(n)`) is fine. Searching many times or matching two lists? Build a lookup table (`O(n)` once, then `O(1)` forever).

---

### 📌 Grouping & Counting Frequency with `.reduce()` (`VO7`)

**What it means:**
Walks through an array once and counts how many times each value appears, storing the result in an object, like tallying votes on a whiteboard by adding a mark next to each option.

- **Pro:** Counts every unique item in **one single `O(n)` pass** without looping separately for each value
- **Gotcha:** Adding `+ 1` directly to a new key gives `NaN` (`undefined + 1`), so always initialize new keys to `1` (or default to `0`) and never forget `return table`

**Example:**
```js
const surveyResponses = ["A", "C", "B", "A", "B", "B", "C", "A", "B", "D", "A", "C", "B", "A"];

// Step-by-step version
const count = surveyResponses.reduce((table, response) => {
  if (table[response]) {
    table[response] += 1;
  } else {
    table[response] = 1;
  }
  return table;
}, {});

// Clean shorthand (same logic in 1 line)
const shortCount = surveyResponses.reduce((table, response) => {
  table[response] = (table[response] || 0) + 1;
  return table;
}, {});

console.log(count); // { A: 5, C: 3, B: 5, D: 1 }
```

💡 **Rule of thumb:** Whenever you need to count occurrences (votes, tags, words, or order statuses), use `.reduce()` starting with `{}` and `table[key] = (table[key] || 0) + 1`.

---

### 📌 Grouping & Aggregating Objects by Category (`VO8`)

**What it means:**
Groups records by a shared field (like `category`) while calculating summary stats (`totalRevenue`, `itemCount`) for each group in one pass, like sorting receipts into folders and writing the total on each folder.

- **Pro:** Computes multiple metrics per group in **`O(n)` time** instead of filtering and summing each category separately
- **Gotcha:** Always initialize the category bucket (`if (!table[category])`) before adding numbers to it, or you will hit a `TypeError`

**Example:**
```js
const sales = [
  { category: "Electronics", item: "Laptop", price: 1200, quantity: 1 },
  { category: "Books", item: "JS Basics", price: 30, quantity: 2 },
  { category: "Electronics", item: "Mouse", price: 25, quantity: 2 },
];

const totalSalesByCategory = sales.reduce((table, { category, price, quantity }) => {
  if (!table[category]) {
    table[category] = { totalRevenue: 0, itemCount: 0 };
  }
  table[category].totalRevenue += price * quantity;
  table[category].itemCount += quantity;
  return table;
}, {});

// { Electronics: { totalRevenue: 1250, itemCount: 3 }, Books: { totalRevenue: 60, itemCount: 2 } }
```

💡 **Rule of thumb:** For dashboard summaries (sales by category, expenses by month), initialize a default stats object the first time you see each key, then update its fields.

---

### 📌 Denormalizing Data (Client-Side Join) (`VO9`)

**What it means:**
Combines two separate arrays (like `users` and `posts`) into one nested structure by grouping the second array into a lookup table first, like pre-sorting mail into apartment mailboxes before handing each resident their bundle.

- **Pro:** Runs in **`O(n + m)` time** instead of slow nested loops (`users.map` + `posts.filter` = **`O(n * m)`**)
- **Gotcha:** Always fallback to `|| []` when accessing `postsByUserId[user.id]` so users with zero posts still get an empty array instead of `undefined`

**Example:**
```js
// 1. Group posts by userId: O(m)
const postsByUserId = posts.reduce((table, post) => {
  if (!table[post.userId]) {
    table[post.userId] = [];
  }
  table[post.userId].push(post);
  return table;
}, {});

// 2. Attach each user's posts in O(1) per user: O(n)
const usersWithPosts = users.map((user) => ({
  ...user,
  posts: postsByUserId[user.id] || [],
}));
```

💡 **Rule of thumb:** Never put `.filter()` or `.find()` inside `.map()` on large arrays. Build a lookup table first, then join in `O(1)` per item.

---

### 📌 Binning / Resampling Time Series Data (`VO10`)

**What it means:**
Rounds timestamps down into fixed time buckets (like every 30 minutes) and groups events per bucket, like putting every ticket stamped between `10:00` and `10:29` into the `"10:00"` box.

- **Pro:** Turns noisy raw timestamps into clean chart-ready intervals in **`O(n)` time**
- **Gotcha:** Always work in **milliseconds** (`date.getTime()`), and make sure `INTERVAL` is in milliseconds too (`30 * 60 * 1000` for 30 minutes)

**Example:**
```js
const INTERVAL = 30 * 60 * 1000; // 30 mins in ms

const getBinTimestamp = (timestamp) => {
  const ms = new Date(timestamp).getTime();
  const floored = Math.floor(ms / INTERVAL) * INTERVAL;
  return new Date(floored).toISOString();
};

const binnedData = events.reduce((acc, event) => {
  const bin = getBinTimestamp(event.timestamp);
  if (!acc[bin]) {
    acc[bin] = { total: 0 };
  }
  acc[bin].total += 1;
  return acc;
}, {});
```

💡 **Rule of thumb:** To snap any timestamp down to a fixed interval, memorize the formula: `Math.floor(ms / INTERVAL) * INTERVAL`.

---

## Mission 1 - Module 3 (Data Structures Notes)

### 📌 Stateless vs Stateful (`VO1`)

**What it means:**
**Stateless** code forgets everything as soon as it finishes running, while **stateful** code remembers its previous data across calls, like a pocket calculator that resets to `0` after every press vs one that keeps a running total.

- **Pro:** Stateful objects/closures let data persist over time (counters, carts, user sessions)
- **Gotcha:** Shared mutable state can cause surprises if two parts of your app modify the same object unexpectedly

**Example:**
```js
// Stateless: resets count to 0 on every call
const addOnce = (amount) => {
  let count = 0;
  return count + amount;
};

// Stateful: remembers count using `this.count`
const counter = {
  count: 0,
  add(amount) {
    this.count += amount;
  },
};

counter.add(2);
counter.add(3); // counter.count is now 5
```

💡 **Rule of thumb:** Keep helper functions stateless whenever possible; use stateful structures only when data genuinely needs to persist across steps.

---

### 📌 Closures vs ES6 Classes for State (`VO2`)

**What it means:**
Both **closures** and **ES6 classes** let you create multiple independent stateful instances, like manufacturing separate tally clickers so clicking one does not change another.

- **Pro:** Classes (`new Counter(0)`) give a clean blueprint with shared methods on the prototype, while closures keep internal variables truly private
- **Gotcha:** Always call a class with the `new` keyword, and remember each instance has its own separate `this.count`

**Example:**
```js
class Counter {
  constructor(count = 0) {
    this.count = count;
  }

  add(amount) {
    this.count += amount;
  }

  print() {
    console.log(this.count);
  }
}

const counter1 = new Counter(0);
const counter2 = new Counter(10);

counter1.add(5);  // 5
counter2.add(20); // 30 (independent state!)
```

💡 **Rule of thumb:** Use a **closure** for a quick single-purpose stateful function; use a **class** when modeling structured data types (like Stack, Queue, or LinkedList) with multiple methods.

---

### 📌 Stack Data Structure - LIFO (`VO3`)

**What it means:**
A **Stack** follows **LIFO (Last In, First Out)**, where items are added and removed only from the top, like a stack of plates where you always wash or grab the top plate first.

- **Pro:** Every core operation (`push`, `pop`, `peek`, `isEmpty`) runs in **`O(1)` instant time** with an array
- **Gotcha:** Calling `pop()` or `peek()` on an empty stack returns `undefined`, so always check `isEmpty()` first

**Big O Complexity:**
- `push(value)` -> **`O(1)`**
- `pop()` -> **`O(1)`**
- `peek()` -> **`O(1)`**
- `print()` -> **`O(n)`**

**Example:**
```js
class Stack {
  constructor() {
    this.items = [];
  }

  push(value) { this.items.push(value); }                               // O(1)
  pop() { return this.isEmpty() ? undefined : this.items.pop(); }       // O(1)
  peek() { return this.isEmpty() ? undefined : this.items[this.items.length - 1]; } // O(1)
  isEmpty() { return this.items.length === 0; }                         // O(1)
}
```

💡 **Rule of thumb:** Reach for a Stack whenever the **most recent** item must be processed first (Undo/Redo, browser Back button, function Call Stack, bracket matching).

---

### 📌 Queue Data Structure - FIFO (`VO4`)

**What it means:**
A **Queue** follows **FIFO (First In, First Out)**, where items join at the back (`enqueue`) and leave from the front (`dequeue`), like people waiting in a ticket line.

- **Pro:** Simple to build with an array for small lists (`push` to add, `shift` to remove)
- **Gotcha:** Array `.shift()` is **`O(n)`** because removing index `0` forces every remaining item to shift left by one spot

**Big O Complexity (Array-Based):**
- `enqueue(value)` -> **`O(1)`**
- `dequeue()` -> **`O(n)`** ⚠️ slow on large queues due to `.shift()`
- `peek()` -> **`O(1)`**

**Example:**
```js
class Queue {
  constructor() {
    this.items = [];
  }

  enqueue(value) { this.items.push(value); }                         // O(1)
  dequeue() { return this.isEmpty() ? undefined : this.items.shift(); } // O(n)
  peek() { return this.isEmpty() ? undefined : this.items[0]; }      // O(1)
  isEmpty() { return this.items.length === 0; }                      // O(1)
}
```

💡 **Rule of thumb:** Use a Queue whenever tasks must be handled in **arrival order** (print jobs, API request queues, BFS), and switch to a Linked List Queue when performance matters.

---

### 📌 Singly Linked List (`VO6` - `VO10`)

**What it means:**
A chain of **Nodes** where each node holds a `value` and a `next` pointer to the next node, like a treasure hunt where each clue only tells you the location of the next clue.

- **Pro:** Adding at the start (`prepend`) or end (`append` with a `tail` pointer) is **`O(1)`**, with zero array shifting
- **Gotcha:** No instant index access (`list[5]` does not exist); reaching the middle requires walking node-by-node from `head` (`O(n)`), and always update `head`, `tail`, and `length` on edge cases (empty list or 1-node list)

**Big O Complexity:**
- `append(value)` / `prepend(value)` -> **`O(1)`**
- `insert(index, value)` / `remove(index)` -> **`O(1)`** at head/tail, **`O(n)`** in the middle
- `_traverseToIndex(index)` / `print()` -> **`O(n)`**

**Example:**
```js
class Node {
  constructor(value) {
    this.value = value;
    this.next = null;
  }
}

class LinkedList {
  constructor() {
    this.head = null;
    this.tail = null;
    this.length = 0;
  }

  append(value) {
    const newNode = new Node(value);
    if (!this.head) {
      this.head = this.tail = newNode;
    } else {
      this.tail.next = newNode;
      this.tail = newNode;
    }
    this.length++;
    return this;
  }

  prepend(value) {
    const newNode = new Node(value);
    if (!this.head) {
      this.head = this.tail = newNode;
    } else {
      newNode.next = this.head;
      this.head = newNode;
    }
    this.length++;
    return this;
  }
}
```

💡 **Rule of thumb:** Choose a Linked List when you frequently insert/remove at the front or ends without resizing; choose an Array when you need fast `O(1)` random access by index.

---

### 📌 Queue Implemented with Linked List (`VO11`)

**What it means:**
Replaces the array inside a Queue with `first` (head) and `last` (tail) linked-list nodes so both adding to the back and removing from the front happen by moving a single pointer.

- **Pro:** Fixes the array Queue's biggest flaw: **both `enqueue()` and `dequeue()` are now `O(1)`**
- **Gotcha:** When removing the **last remaining node** (`this.first === this.last`), you must also reset `this.last = null` to avoid a stale pointer

**Big O Complexity (Linked-List-Based):**
- `enqueue(value)` -> **`O(1)`**
- `dequeue()` -> **`O(1)`** (upgraded from `O(n)`!)
- `peek()` / `isEmpty()` / `size()` -> **`O(1)`**

**Example:**
```js
class Queue {
  constructor() {
    this.first = null;
    this.last = null;
    this.length = 0;
  }

  enqueue(value) {
    const newNode = new Node(value);
    if (this.isEmpty()) {
      this.first = this.last = newNode;
    } else {
      this.last.next = newNode;
      this.last = newNode;
    }
    this.length++;
    return this;
  }

  dequeue() {
    if (this.isEmpty()) return undefined;
    const removed = this.first;
    if (this.first === this.last) this.last = null;
    this.first = this.first.next;
    this.length--;
    return removed.value;
  }

  peek() { return this.first ? this.first.value : undefined; }
  isEmpty() { return this.length === 0; }
}
```


💡 **Rule of thumb:** In real-world systems or interviews, always implement a Queue with a **Linked List** (not `.shift()`) so `dequeue()` stays `O(1)` even at massive scale.
