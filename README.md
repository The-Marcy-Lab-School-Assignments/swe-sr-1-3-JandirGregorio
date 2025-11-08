# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:

- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf).

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

### Array.prototype.indexOf()

According to MDN, in **JavaScript**, the `Array.prototype.indexOf()` method returns the **first index** at which a given element can be found in the array. It uses a **strictly equal operator** (`===`) to find the given element in an array. If the element is not found, it returns `-1`. `indexOf` can take up to arguments:

1. `indexOf(searchElement)`
2. `indexOf(searchElement, fromIndex)` (fromIndex is an optional parameter).

### Array.prototype.findIndex()

The `Array.prototype.findIndex()` method returns the **first index** of the first element in an array that '_passes_' a given condition. It returns `-1` if no element satisfied the condition. As opposed to `indexOf`, `findIndex` takes a **callback function** as its argument. The callback function can take up to three arguments:

1. `element` - The current element when iterating through the array.
2. `index` - The current index of the element in the array.
3. `array` - The array we are iterating through.

### Key Difference and When to Use Them

Use `indexOf` when you're looking for the index of a known element in an array. It's concise and optimized for this specific task since it uses a **strictly equal operator**.

`findIndex` gives more flexibility when looking for the index of an element. I can specify a **conditional expression** that the element needs to pass.

It's important to note that both methods iterate through the array, so the time complexity will be **O(n)** in the worst case.

### Examples

#### Using `indexOf`

```js
const fruits = ["apple", "mango", "pineapple", "orange", "banana"];

const grape = fruits.indexOf("mango"); // returns 1
const grape = fruits.indexOf("grape"); // returns -1
```

#### Using `findIndex`

`findIndex` is useful when working with more complex data structures like an array of objects.

```js

const users = [
    {id: 123, name: 'Jose'},
    {id: 456, name: 'Maria'},
    {id: 678, name: 'Andrea'}
];

const mariaIndex = users.findIndex((user) = > user.id === 456); // returns 1
```
