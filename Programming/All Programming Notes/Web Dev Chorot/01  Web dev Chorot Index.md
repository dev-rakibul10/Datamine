# is `let` Hoisted in JavaScript?

**Answer: Yes!** But there's a catch.

Let's look at the following example:

```js
age = 45;
console.log(age);

let age = 25;
console.log(age);

age = 65;
console.log(age);
```

If you run this code, you'll get the following error:

```
ReferenceError: Cannot access 'age' before initialization
```

Now, you might wonder: **If** `**let**` **is hoisted, why are we getting a** `**ReferenceError**`**?**

The reason is something called the **Temporal Dead Zone (TDZ)**.

## What is the Temporal Dead Zone (TDZ)?

When JavaScript encounters a variable declared with `let`, it hoists the variable to the top of its scope during the creation phase.

However, unlike `var`, a `let` variable is **not initialized with** `**undefined**`.

Instead, it remains uninitialized until JavaScript reaches its actual declaration.

The period between entering the scope and initializing the variable is called the **Temporal Dead Zone (TDZ)**.

Think of it as a _red zone_ 🚫 where the variable exists, but you aren't allowed to access it yet.

### Let's visualize it

```js
// 🚫 Temporal Dead Zone starts
// 🚫 age exists but is not initialized

age = 45; // ReferenceError!
console.log(age); // Never executes

let age = 25; // TDZ ends; age is initialized

console.log(age); // 25

age = 65;
console.log(age); // 65
```

### Key Takeaways

- `let` variables are hoisted.
    
- They are hoisted but remain **uninitialized**.
    
- Accessing a variable inside its TDZ throws a `ReferenceError`.
    
- The TDZ ends when the variable's declaration is evaluated.
    

**Remember:** Hoisting doesn't mean you can access a variable before its declaration. It simply means JavaScript processes the declaration before executing the code.


# JavaScript Execution Context, Call Stack & Main Thread

## 1. JavaScript Runtime (The Factory)

Think of JavaScript as a big furniture factory.

Raw materials come into the factory, workers process them, and eventually we get finished furniture.

We can compare the entire factory to the **JavaScript Runtime**.

Inside this factory, we have different things responsible for handling the production process.

## 2. Main Thread (The Production Line)

The main thread is like the production line where everything gets processed.

- JavaScript executes synchronous code on a single main thread.
    
- It processes one task at a time.
    
- It doesn't move to the next synchronous instruction until the current one finishes.
    

Think of it as a single production line where one job gets processed at a time.

## 3. Execution Context (EC)

Now imagine that our factory has multiple workstations, and each workstation has its own working environment.

That's similar to an **Execution Context (EC)**.

An Execution Context is an environment where JavaScript code is evaluated and executed.

There are mainly 3 types of Execution Context:

1. **Global Execution Context (GEC):** Created when JavaScript starts executing our program.
    
2. **Function Execution Context (FEC):** Created whenever a function is called.
    
3. **Eval Execution Context:** Created when code runs through `eval()`.
    

Every execution context goes through two phases:

### A. Creation Phase (Memory Creation Phase)

Before executing the code, JavaScript prepares the environment.

- Variables are registered.
    
- Function declarations are stored.
    
- Memory is allocated for the required bindings.
    
- `var` variables are initialized with `undefined`.
    
- `let` and `const` variables remain uninitialized until their declarations are evaluated (TDZ).
    

### B. Execution Phase

Now JavaScript actually starts executing the code line by line.

- Values are assigned to variables.
    
- Functions are called.
    
- Expressions are evaluated.
    
- Other instructions are executed.
    

## 4. Call Stack (The Manager)

Now imagine there's a manager in our factory who keeps track of which workstation is currently working and which task needs to finish first.

That's our **Call Stack**.

The Call Stack keeps track of active Execution Contexts.

It follows the **LIFO (Last In, First Out)** principle.

For example:

```js
function first() {
    second();
}

function second() {
    third();
}

function third() {
    console.log("Hello!");
}

first();
```

Here's what happens:

1. Global Execution Context gets pushed onto the stack.
    
2. `first()` gets called and pushed onto the stack.
    
3. `second()` gets called and pushed onto the stack.
    
4. `third()` gets called and pushed onto the stack.
    
5. `third()` finishes and gets popped.
    
6. `second()` finishes and gets popped.
    
7. `first()` finishes and gets popped.
    

Eventually, only the Global Execution Context remains.

## 5. Quick Recap

|Concept|My Analogy|
|---|---|
|JavaScript Runtime|The entire factory|
|Main Thread|The production line|
|Execution Context|An individual workstation|
|Creation Phase|Preparing the workstation|
|Execution Phase|Processing the instructions|
|Call Stack|The manager tracking active tasks|

**Remember:** JavaScript uses Execution Contexts to manage code execution, the Call Stack to track active contexts, and the Main Thread to execute synchronous JavaScript code.

**String Interpolation/Template Interpolation:** String interpolation is the process of embedding variables or expressions inside a string using `${}` syntax within template literals (backticks) in JavaScript.


# forEach() vs map() in JavaScript

Both `forEach()` and `map()` are higher-order array methods that iterate over array elements and execute a callback function for each element.

## 1. forEach()

`forEach()` iterates over each element of an array and executes a callback function. It doesn't create a new array and always returns `undefined`.

```js
const fruits = ["apple", "mango", "banana"];

fruits.forEach((fruit) => {
  console.log(fruit);
});
```

**Under the hood (simplified):**

```js
function myForEach(fn) {
  for (let i = 0; i < fruits.length; i++) {
    fn(fruits[i]);
  }
}
```

## 2. map()

`map()` iterates over each element of an array, executes a callback function, and collects its return values into a **new array**. It doesn't modify the original array automatically.

```js
const nums = [10, 20, 30];

const result = nums.map((num) => num * 3);

console.log(result); // [30, 60, 90]
console.log(nums);   // [10, 20, 30]
```

**Under the hood (simplified):**

```js
function myMap(fn) {
  const result = [];

  for (let i = 0; i < nums.length; i++) {
    const currElement = nums[i];
    const newElement = fn(currElement);

    result.push(newElement);
  }

  return result;
}
```

## 3. Key Differences

|Feature|forEach()|map()|
|---|---|---|
|Iterates over array|Yes|Yes|
|Executes callback|Yes|Yes|
|Creates new array|No|Yes|
|Returns|`undefined`|New array|
|Modifies original automatically|No|No|

## Remember

- **forEach()** → Iterate over elements and perform an operation.
    
- **map()** → Iterate over elements, transform them, and return a new array.
    

**Important:** `map()` doesn't create a copy of the original array first. It processes the original array and stores the callback's return values in a newly created array.


# JavaScript Array Methods: map(), filter() & reduce()

These are built-in Higher-Order Functions (HOFs) that iterate over an array and perform different operations.

## 1. map() – Transform Every Element

- Iterates over every element.
    
- Performs an operation on each element.
    
- Returns a new array.
    
- Usually maintains the same number of elements.
    

```
const numbers = [1, 2, 3, 4];

const doubled = numbers.map(num => num * 2);

console.log(doubled); // [2, 4, 6, 8]
```

**Remember:** map() = Transform every item.

## 2. filter() – Select Specific Elements

- Iterates over every element.
    
- Checks whether an element satisfies a condition.
    
- Returns a new array containing only matching elements.
    
- Can return fewer elements than the original array.
    

```
const numbers = [1, 2, 3, 4, 5];

const result = numbers.filter(num => num > 2);

console.log(result); // [3, 4, 5]
```

**Remember:** filter() = Keep only matching items.

## 3. reduce() – Accumulate Values

- Iterates over every element.
    
- Uses an accumulator to maintain a running result.
    
- Returns one final accumulated value (or another single result).
    

```
const numbers = [1, 2, 3, 4];

const total = numbers.reduce((acc, num) => {
  return acc + num;
}, 0);

console.log(total); // 10
```

**Remember:** reduce() = Combine multiple items into one result.

## Quick Comparison

|Feature|map()|filter()|reduce()|
|---|---|---|---|
|Purpose|Transform|Select|Accumulate|
|Returns|New array|New array|Single result|
|Elements|Usually same count|Same or fewer|One result|
|Callback|Transformed value|Boolean condition|Updated accumulator|

## Real-Life Analogy: Online Shop

Imagine you own an online shop:

- **map()** → Give every product a 10% discount.
    
- **filter()** → Select products costing more than ৳5,000.
    
- **reduce()** → Calculate the total price of all products.
    

## Important Points

- All three methods are Higher-Order Functions because they accept callback functions.
    
- They do not directly mutate the original array.
    
- These are array methods, not methods for plain objects. Use `Object.values()` or `Object.entries()` to work with object data.
    

**Final Revision:**

- `map()` = Change things.
    
- `filter()` = Pick things.
    
- `reduce()` = Combine things.

# Object.freeze() vs Object.seal()

Both methods prevent adding and deleting properties, but differ in modifying existing properties.

### 1. Object.freeze()

- Cannot add new properties.
    
- Cannot delete existing properties.
    
- Cannot modify existing properties.
    
- Makes the object non-extensible.
    

### 2. Object.seal()

- Cannot add new properties.
    
- Cannot delete existing properties.
    
- Can modify existing writable properties.
    
- Makes the object non-extensible.
    



### Quick Comparison

|Operation|freeze()|seal()|
|---|---|---|
|Add properties|❌|❌|
|Delete properties|❌|❌|
|Modify properties|❌|✅|
|Non-extensible|✅|✅|

### Example

```js
const user = { name: "Rakib", age: 21 };

Object.freeze(user); // Prevents all property changes
Object.seal(user);   // Allows modifying existing properties
```

### Important Points

- Both methods are **shallow**, meaning nested objects can still be modified.
    
- `Object.isFrozen()` checks whether an object is frozen.
    
- `Object.isSealed()` checks whether an object is sealed.
    

**Remember:**

- `freeze()` = Locks everything.
    
- `seal()` = Locks structure but allows editing existing writable properties.




# Pure Functions in JavaScript

A **pure function** is a function that:

1. Always returns the same output for the same input.
    
2. Does not cause side effects (modify external variables, objects, or states).
    

**Example:**

```js
function add(a, b) {
  return a + b;
}

add(2, 3); // 5
add(2, 3); // 5
```

**Impure Function Example:**

```js
let count = 10;

function increment() {
  count++; // Modifies an external variable
  return count;
}
```

**Remember:**

- Pure function = Same input, same output, no side effects.
    
- Impure function = May produce different outputs or cause side effects.

# Function Declaration vs Function Expression vs Arrow Function

## 1. Function Declaration

A function created directly using the `function` keyword without assigning it to a variable.

```
function greet() {
  console.log("Hello!");
}

greet();
```

**Characteristics:**

- Uses the `function` keyword.
    
- Fully hoisted (can be called before declaration).
    
- Has its own `this`.
    
- Has its own `arguments` object.
    

## 2. Function Expression

A function assigned to a variable.

```
const greet = function () {
  console.log("Hello!");
};

greet();
```

**Characteristics:**

- Function is assigned to a variable.
    
- Cannot be accessed before initialization when using `let` or `const`.
    
- Has its own `this`.
    
- Has its own `arguments` object.
    

## 3. Arrow Function

A shorter way of writing functions using the `=>` syntax.

```
const greet = () => {
  console.log("Hello!");
};

greet();
```

**Characteristics:**

- Uses arrow syntax (`=>`).
    
- Does not have its own `this`.
    
- Does not have its own `arguments` object.
    
- Inherits `this` from its surrounding (lexical) scope.
    
- Cannot be used as a constructor with `new`.
    

## Quick Comparison

|Feature|Declaration|Expression|Arrow|
|---|---|---|---|
|Syntax|`function`|`function`|`=>`|
|Own `this`|✅|✅|❌|
|Own `arguments`|✅|✅|❌|
|Hoisted|Yes|No*|No*|
|Can use `new`|✅|✅|❌|

_Function expressions assigned to_ `_let_` _or_ `_const_` _cannot be accessed before initialization._

## Example: arguments Object

```js
function normalFunction() {
  console.log(arguments);
}

const arrowFunction = () => {
  console.log(arguments);
};
```

- Regular functions have their own `arguments` object.
    
- Arrow functions don't have their own `arguments` object, but can access one from an enclosing regular function.
    

**Remember:**

- Declaration = Function defined directly.
    
- Expression = Function assigned to a variable.
    
- Arrow = Shorter syntax, no own `this` or `arguments`.

# IIFE (Immediately Invoked Function Expression)

An **IIFE** is a function expression that is defined and executed immediately after its creation.

### Example

```js
(function () {
  console.log("Hello World!");
})();
```

### Arrow Function IIFE

```js
(() => {
  console.log("Hello World!");
})();
```

### Why use IIFE?

- Creates a private scope.
    
- Prevents polluting the global scope.
    
- Avoids unwanted variable conflicts.
    

**Remember:** IIFE = Define + Execute Immediately.

No need to call the function separately.


# Higher-Order Functions (HOF)

A **Higher-Order Function** is a function that does at least one of the following:

1. Takes another function as an argument.
    
2. Returns another function.
    

### Example 1: Taking a function as an argument

```js
function greet(name) {
  return `Hello ${name}`;
}

function processUser(callback) {
  console.log(callback("Rakib"));
}

processUser(greet);
```

Here, `processUser()` is a Higher-Order Function because it accepts another function as an argument.

### Example 2: Returning a function

```js
function multiplier(x) {
  return function (y) {
    return x * y;
  };
}

const double = multiplier(2);

console.log(double(5)); // 10
```

Here, `multiplier()` is a Higher-Order Function because it returns another function.

**Remember:** HOF = Takes a function OR Returns a function.


# Understanding `this` in JavaScript

`this` refers to the object associated with the current function execution. Its value depends on how the function is called.

## 1. Normal Case (Object Method)

When a regular function is called through an object, `this` refers to that object.

```
const user = {
  name: "Rakib",

  greet() {
    console.log(this.name);
  }
};

user.greet(); // Rakib
```

**Remember:** `this` refers to the object before the dot.

## 2. Nested Function Case

A regular nested function does not inherit `this` from its parent function.

```
const user = {
  name: "Rakib",

  greet() {
    function sayHello() {
      console.log(this.name);
    }

    sayHello();
  }
};

user.greet();
```

- In strict mode, `this` is `undefined`.
    
- In non-strict mode, `this` refers to the global object.
    

**Remember:** Regular nested functions have their own `this`, determined by how they are called.

### Solution: Use an Arrow Function

Arrow functions inherit `this` from their surrounding lexical scope.

```
const user = {
  name: "Rakib",

  greet() {
    const sayHello = () => {
      console.log(this.name);
    };

    sayHello();
  }
};

user.greet(); // Rakib
```

## 3. Detached Function / Method Case

A detached method is a method separated from its original object and called independently.

```
const user = {
  name: "Rakib",

  greet() {
    console.log(this.name);
  }
};

const detachedGreet = user.greet;

detachedGreet(); // undefined (strict mode)
```

When a method is detached, it loses its original object's `this` binding.

- In strict mode, `this` becomes `undefined`.
    
- In non-strict mode, `this` defaults to the global object.
    

**Remember:** A regular function's `this` depends on how it is called, not where it is defined.

## Quick Revision

|Case|`this` refers to|
|---|---|
|Object method|The calling object|
|Nested regular function|Depends on how it's called|
|Nested arrow function|Inherits parent's `this`|
|Detached regular method|No original object binding|

**Golden Rule:**

- Regular function → Own `this`.
    
- Arrow function → Inherits `this` from surrounding scope.
    
- Detached method → Loses its original object binding.
# `this` in Nested Functions — Interview Question

### Example

```
const filmSet = {
  crew: "Spot boys",

  prepareProps() {
    console.log(`Outer this.crew: ${this.crew}`);

    function arrangeChairs() {
      console.log(`Inner this.crew: ${this.crew}`);
    }
    arrangeChairs();

    const arrangeLights = () => {
      console.log(`Arrow this.crew: ${this.crew}`);
    };
    arrangeLights();
  },
};

filmSet.prepareProps();
```

### Output (in strict mode / ES modules)

```
Outer this.crew: Spot boys
TypeError: Cannot read properties of undefined (reading 'crew')
```

The error occurs inside `arrangeChairs()`, so execution stops before `arrangeLights()` runs.

### Why does this happen?

**1. Outer method — Regular function**

```
filmSet.prepareProps();
```

- Called through `filmSet`.
    
- Therefore, `this` refers to `filmSet`.
    
- Output: `"Spot boys"`.
    

**2. Nested regular function**

```
function arrangeChairs() {
  console.log(this.crew);
}
arrangeChairs();
```

- Called as a normal function, not as an object method.
    
- It does not inherit `this` from `prepareProps()`.
    
- In strict mode, `this` is `undefined`.
    
- Accessing `this.crew` throws a TypeError.
    

**3. Nested arrow function**

```
const arrangeLights = () => {
  console.log(this.crew);
};
arrangeLights();
```

- Arrow functions do not have their own `this`.
    
- They inherit `this` from their surrounding scope.
    
- Here, the surrounding method's `this` refers to `filmSet`.
    
- Output: `"Spot boys"`.
    

### Corrected output

If you remove the `arrangeChairs()` call or fix it, the output becomes:

```
Outer this.crew: Spot boys
Arrow this.crew: Spot boys
```

### Interview takeaways

|Function type|How `this` is determined|
|---|---|
|Object method|The object before the dot|
|Nested regular function|How the function is called|
|Nested arrow function|Inherits `this` from surrounding scope|
|Detached regular method|Loses its original object binding|

**Remember:** Regular functions get their own `this` based on how they're called. Arrow functions inherit `this` from their surrounding scope.

**Interview tip:** If an interviewer asks how to make a nested regular function access the outer method's `this`, you can use an arrow function, `bind()`, or `const self = this`.


ain't no way dwag this is sgiiiiiiiiit
