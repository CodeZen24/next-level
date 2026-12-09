# next-level

## Mission 1 - Module 2 (JavaScript Notes)

### 📌 In-Place Sorting (JavaScript)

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

### 📌 String Sorting with `localeCompare()` (JavaScript)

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

### 📌 Flattening Arrays with `.flat()` & Removing Duplicates (JavaScript)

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

### 📌 Checking Conditions with `.some()` (JavaScript)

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

### 📌 Creating Arrays with `Array.from()` (JavaScript)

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

### 📌 Array `.reduce()` (JavaScript)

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

### 📌 Lookup Table with `.reduce()` & Big O (JavaScript)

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
