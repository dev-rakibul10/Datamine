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
    

```js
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
    

```js
const numbers = [1, 2, 3, 4, 5];

const result = numbers.filter(num => num > 2);

console.log(result); // [3, 4, 5]
```

**Remember:** filter() = Keep only matching items.

## 3. reduce() – Accumulate Values

- Iterates over every element.
    
- Uses an accumulator to maintain a running result.
    
- Returns one final accumulated value (or another single result).
    

```js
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

```js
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

```js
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

```js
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

```js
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

```js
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

```js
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

```js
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

```js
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

```js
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

```js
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



# JavaScript: call(), apply() & bind()

## Basic Concept

`call()`, `apply()`, and `bind()` are used to control the value of `this` inside a function.

Think of a chef working in different kitchens.

- `call()` and `apply()` → Basic chef (kitchen) → Immediately invokes the function.
    
- `bind()` → Creates a new chef (function) with a kitchen already assigned → Invokes it later.
    

## 1. call()

`call()` invokes a function immediately with a specific `this` value.

It accepts arguments individually, separated by commas.

```js
function cookDish(ingredient, style) {
  console.log(arguments);
  return `${this.name} prepares ${ingredient} in ${style} style!`;
}

const shrmaKitchen = { name: "Sharma jis Kitchen" };
const GuptaKitchen = { name: "Gupta jis Kitchen" };
```

Normally, we cannot pass the kitchen object as an argument and expect it to become `this`.

```js
console.log(cookDish(shrmaKitchen, "paav bhaji", "laturkar"));
```

Output:

```js
[Arguments] { '0': { name: 'Sharma jis Kitchen' }, '1': 'paav bhaji', '2': 'laturkar' }

undefined prepares [object Object] in paav bhaji style!
```

Why?

Because the kitchen object was passed as a normal argument. It wasn't assigned to `this`.

**Using call():**

```js
console.log(
  cookDish.call(shrmaKitchen, "paav bhaji", "laturkar")
);
```

Output:

```js
[Arguments] { '0': 'paav bhaji', '1': 'laturkar' }

Sharma jis Kitchen prepares paav bhaji in laturkar style!
```

Here:

- First argument → `this` value (kitchen).
    
- Remaining arguments → Actual function parameters.
    

## 2. apply()

`apply()` also invokes a function immediately with a specific `this` value.

The only difference is that it accepts the function arguments as a single array-like collection.

```js
const guptaOrder = ["Chole kulche", "Punjabi Dhaba"];

console.log(cookDish.apply(GuptaKitchen, guptaOrder));
```

Output:

```js
[Arguments] { '0': 'Chole kulche', '1': 'Punjabi Dhaba' }

Gupta jis Kitchen prepares Chole kulche in Punjabi Dhaba style!
```

Here:

- First argument → `this` value.
    
- Second argument → Array containing the remaining arguments.
    

The function automatically receives the array elements as individual parameters.

**Use apply() when you already have arguments stored in an array-like collection.**

### Another example of apply()

```js
const bills = [100, 30, 45, 29, 34];

console.log(Math.max.apply(null, bills));
```

Output:

```
100
```

Modern alternative using the spread operator:

```
console.log(Math.max(...bills));
```

Both achieve the same result here.

## 3. bind()

Unlike `call()` and `apply()`, `bind()` does not invoke the function immediately.

Instead, it returns a NEW function with a predefined `this` value.

Think of it like assigning a permanent kitchen to a chef. The chef can now work whenever you call that new function.

```js
function reportDelivery(location, status) {
  return `${this.name} at ${location}: ${status}`;
}

const deliveryBoy = { name: "Ranveer" };
```

### Using call()

```js
console.log(
  reportDelivery.call(deliveryBoy, "Lyari", "Ordered")
);
```

Output:

```
Ranveer at Lyari: Ordered
```

### Using apply()

```js
console.log(
  reportDelivery.apply(deliveryBoy, ["Marse", "Pick up"])
);
```

Output:

```
Ranveer at Marse: Pick up
```

### Using bind()

```js
const bindReport = reportDelivery.bind(
  deliveryBoy,
  "Haridwar",
  "Ordered"
);

console.log(bindReport());
```

Output:

```
Ranveer at Haridwar: Ordered
```

What happened?

1. `bind()` created a new function.
    
2. It permanently associated that function with `deliveryBoy` as its `this` value.
    
3. It also stored the provided arguments.
    
4. We invoked the new function later using `bindReport()`.
    

**We can also partially apply arguments.**

```js
const bindReport2 = reportDelivery.bind(deliveryBoy);

console.log(bindReport2("Haridwar", "Ordered"));
```

Here, only `this` is predefined. We pass the remaining arguments when invoking the new function.

## Important Points

1. `call()` → Immediately invokes the function. Arguments are passed individually.
    
2. `apply()` → Immediately invokes the function. Arguments are passed as an array or array-like object.
    
3. `bind()` → Returns a new function with a predefined `this` value. It can also store arguments.
    
4. `call()` and `apply()` return whatever the original function returns.
    
5. `bind()` returns a new function, not the result of executing the original function.
    

## Interview Quick View

|Method|Invokes immediately?|Arguments|
|---|---|---|
|call()|Yes|Individually|
|apply()|Yes|Array / array-like|
|bind()|No|Individually|

## When to Use What?

- **call():** When you want to invoke a function immediately with a specific `this` and individual arguments.
    
- **apply():** When you already have arguments in an array-like collection.
    
- **bind():** When you want to create a reusable function with a predefined `this` value.


# Constructor Functions, `new`, `this` & Prototype

```js
function TataCar(chassisNumber, modelName) {
  // {}
  this.chassisNumber = chassisNumber;
  this.modelName = modelName;
  this.fuelLevel = 100;
}

TataCar.prototype.status = function () {
  return `Tata ${this.modelName} #${this.chassisNumber} | Fuel: ${this.fuelLevel}`;
};

const car1 = new TataCar("MH-101", "Nexon");
const car2 = new TataCar("DL-202", "Harrier");

console.log(car1.modelName);
console.log(car2.modelName);
console.log(car1.status());
console.log(car2.status());

console.log(car1.status === car2.status); // true
```

## How does `new` work?

JavaScript performs four operations when we use the `new` keyword.

```js
const car1 = new TataCar("MH-101", "Nexon");
```

**Step 1: Creates a brand-new empty object.**

```js
// {}
```

**Step 2: Links the new object's internal prototype to** `**TataCar.prototype**`**.**

Every constructor function has a `.prototype` property (unless it's a non-constructable function).

We LINK both of them together.

```js
Object.getPrototypeOf(car1) === TataCar.prototype; // true
```

**Step 3: Binds** `**this**` **to the newly created object and executes the constructor.**

```js
this.chassisNumber = chassisNumber;
this.modelName = modelName;
this.fuelLevel = 100;
```

Now `this` refers to the newly created object.

**Step 4: Automatically returns the newly created object.**

```js
return this;
```

This is implicit. We don't need to write it ourselves.

**Important:** If the constructor explicitly returns an object (including another function), that object is returned instead. Returning a primitive value does not override the newly created object.

## How does Prototype access `this`?

```js
TataCar.prototype.status = function () {
  return `Tata ${this.modelName} #${this.chassisNumber} | Fuel: ${this.fuelLevel}`;
};
```

Think of `TataCar.prototype` as a shared service department for all Tata cars.

Every car has access to this department through its prototype link.

But how does the method know which car is calling it?

**Whoever calls the method becomes the** `**this**` **reference.**

```js
car1.status(); // this = car1
car2.status(); // this = car2
```

Internally, these calls behave approximately like:

```js
TataCar.prototype.status.call(car1);
TataCar.prototype.status.call(car2);
```

The method is shared, but `this` is determined by the calling object.

---

# Factory Functions

A factory function is simply a function that creates and returns a new object without using the `new` keyword.

```js
function createAutoRickshaw(id, route) {
  return {
    id,
    route,
    run() {
      return `Auto ${this.id} running on ${this.route}`;
    },
  };
}

const auto1 = createAutoRickshaw("UP-1", "Lucknow-Kanpur");
const auto2 = createAutoRickshaw("UP-2", "Agra-Mathura");

console.log(auto1.run());
console.log(auto2.run());
```

## Important Points

1. No `new` keyword is required.
    
2. No constructor-based `this` binding.
    
3. Simply returns a fresh object every time.
    
4. Easy to read and beginner-friendly.
    
5. Methods defined inside the returned object are created separately for each invocation.
    

## Factory vs Constructor (Interview Quick View)

|Factory Function|Constructor Function|
|---|---|
|No `new` required|Uses `new`|
|Explicitly returns an object|Implicitly returns the new object|
|Methods are usually created per object|Methods can be shared through prototype|
|No constructor-based `this` binding|Uses `this` to initialize the object|
|More control over object creation|Prototype-based inheritance|

**Memory note:** Factory functions don't automatically have a memory disadvantage. You can also use shared methods through closures or shared objects. The difference depends on how you implement them.

## When to Use Factory?

- When object creation logic is simple.
    
- When you want to avoid `new`.
    
- When you want more control over the returned object.
    
- When you want to encapsulate private variables using closures.





# JavaScript: Prototypal Inheritance & Prototype Chaining

## 1. Object.create()

`Object.create()` creates a new object and links its internal prototype (`[[Prototype]]`) to an existing object.

```js
const prithviraj = {
  name: "Prithviraj",
  generation: "grandfather",
  cookTraditionalDish() {
    return `${this.name} cooks an ancient family recipe`;
  },
};

const raj = Object.create(prithviraj);

console.log(raj); // {}
console.log(raj.name); // Prithviraj
```

**Important:**

- `Object.create(prithviraj)` does NOT copy properties.
    
- It creates a new empty object.
    
- It connects the new object's prototype to `prithviraj`.
    
- Raj can access Prithviraj's properties and methods through the prototype chain.
    

Think of it like a family inheritance system. Raj doesn't need to copy everything from his grandfather. He can access inherited properties and methods.

## 2. Overriding Properties

An object can create its own properties even if the same properties already exist in its prototype.

```js
raj.name = "raj";
raj.generation = "father";

raj.runBusiness = function () {
  return `${this.name} runs the family business`;
};

console.log(raj.name); // raj
console.log(raj.runBusiness()); // raj runs the family business
```

Here, Raj creates his own `name` and `generation` properties.

These properties shadow the inherited properties from Prithviraj.

The original Prithviraj object remains unchanged.

## 3. Prototype Chaining (Multilevel Inheritance)

Now let's introduce another generation.

```js
const ranbir = Object.create(raj);

ranbir.name = "ranbir";
ranbir.generation = "son";

ranbir.makeFilm = function () {
  return `${this.name} directs blockbuster movies`;
};

console.log(ranbir.makeFilm());
console.log(ranbir.runBusiness());
console.log(ranbir.cookTraditionalDish());
```

Output:

```js
ranbir directs blockbuster movies
ranbir runs the family business
ranbir cooks an ancient family recipe
```

**How does it work?**

When we call:

```js
ranbir.cookTraditionalDish();
```

JavaScript searches for the method in the following order:

1. `ranbir` → Not found.
    
2. `raj` → Not found.
    
3. `prithviraj` → Found!
    

JavaScript follows the prototype links until it finds the requested property or reaches `null`.

This is called **Prototype Chaining**.

### How does `this` work here?

Even though `cookTraditionalDish()` belongs to Prithviraj, `this` refers to Ranbir.

Why?

Because `this` depends on the object that calls the method, not the object where the method was originally defined.

```js
ranbir.cookTraditionalDish();

// Equivalent to:
prithviraj.cookTraditionalDish.call(ranbir);
```

**Remember:** The method can be inherited, but `this` refers to the calling object.

---

## 4. Extending Built-in Prototypes

JavaScript already provides built-in objects like:

- Array
    
- Object
    
- String
    
- Number
    
- Function
    

Their instances inherit methods through their respective prototypes.

We can also add our own methods to these prototypes.

This is called **Prototype Augmentation**.

### Example: Adding a custom method to Array.prototype

```js
Array.prototype.last = function () {
  return this[this.length - 1];
};

const numbers = [1, 2, 3, 4, 5];
const names = ["harsh", "Sachin", "Rahul"];

console.log(numbers.last()); // 5
console.log(names.last()); // Rahul
```

**How does it work?**

Every array has an internal prototype link pointing to `Array.prototype`.

```js
Object.getPrototypeOf(numbers) === Array.prototype;
// true
```

When we call:

```
numbers.last();
```

JavaScript searches:

1. Does `numbers` have its own `last()` method? No.
    
2. Does `Array.prototype` have it? Yes!
    
3. Execute the method.
    

Inside the method:

```
this === numbers; // true
```

Therefore:

```
return this[this.length - 1];
```

returns the last element.

**Important:** We added one method to `Array.prototype`, so all arrays can access it through their prototype chain.

---

# 5. Implementing Our Own Array Methods

Interviewers commonly ask us to implement JavaScript methods like:

- `map()`
    
- `filter()`
    
- `reduce()`
    
- `forEach()`
    
- `find()`
    
- `some()`
    
- `every()`
    

These exercises help us understand how higher-order functions work internally.

Implementing an existing API for compatibility is commonly called writing a **Polyfill**.

## Custom map()

`map()` iterates over an array, performs an operation on each element and returns a NEW array.

```js
Array.prototype.myMap = function (callback) {
  const result = [];

  for (let i = 0; i < this.length; i++) {
    result.push(callback(this[i], i, this));
  }

  return result;
};

const nums = [10, 20, 30];

const doubled = nums.myMap((num) => num * 2);

console.log(doubled); // [20, 40, 60]
```

**What are we passing to the callback?**

1. Current element.
    
2. Current index.
    
3. Original array.
    

Here, `this` refers to the array that called `myMap()`.

## Custom filter()

`filter()` creates a NEW array containing only the elements that pass the given condition.

```js
Array.prototype.myFilter = function (callback) {
  const result = [];

  for (let i = 0; i < this.length; i++) {
    if (callback(this[i], i, this)) {
      result.push(this[i]);
    }
  }

  return result;
};

const nums = [10, 15, 20, 25, 30];

const evenNumbers = nums.myFilter((num) => num % 2 === 0);

console.log(evenNumbers); // [10, 20, 30]
```

The callback returns a truthy or falsy value.

- Truthy → Add the element to the new array.
    
- Falsy → Skip the element.
    

## Custom reduce()

`reduce()` processes array elements and combines them into a single accumulated result.

```js
Array.prototype.myReduce = function (callback, initialValue) {
  let accumulator = initialValue;

  for (let i = 0; i < this.length; i++) {
    accumulator = callback(accumulator, this[i], i, this);
  }

  return accumulator;
};

const nums = [10, 20, 30];

const total = nums.myReduce((acc, curr) => acc + curr, 0);

console.log(total); // 60
```

**How does it work?**

1. `accumulator` stores the accumulated result.
    
2. `curr` represents the current element.
    
3. The callback performs an operation.
    
4. The returned value becomes the next accumulator.
    
5. Finally, `reduce()` returns the accumulated result.
    

_Note: These are simplified implementations for understanding the logic. Native methods also handle sparse arrays, missing initial values, invalid callbacks and other edge cases._

---

## 6. Important Differences

|Concept|Meaning|
|---|---|
|Prototype chaining|Accessing inherited properties through prototype links.|
|`Object.create()`|Creates an object with a specified prototype.|
|Prototype augmentation|Adding methods or properties to an existing prototype.|
|Polyfill|Implementing an API to provide missing or compatible functionality.|
|Method overriding|Creating an own property that shadows an inherited property.|

## 7. Important Warning

Avoid modifying built-in prototypes in production projects.

```
Array.prototype.myMap = function () {};
```

Why?

- It modifies a globally shared object.
    
- Other libraries might use the same property name.
    
- It can create unexpected conflicts.
    
- It can affect unrelated parts of an application.
    

For learning and interview practice, it's perfectly fine.

For production, prefer standalone utility functions or your own classes and objects.

---

## Final Takeaways

1. JavaScript uses prototype-based inheritance.
    
2. `Object.create()` establishes a prototype relationship without copying properties.
    
3. JavaScript searches the prototype chain when a property is not found on the current object.
    
4. `this` depends on how a method is called, even when that method is inherited.
    
5. We can extend built-in prototypes, but should avoid doing so in production.
    
6. Implementing `map`, `filter` and `reduce` helps us understand callbacks, higher-order functions, loops and `this`.
    

**Mental model:** Prototype chaining is like a family inheritance system. Each generation can have its own properties and methods while accessing abilities from previous generations.