**jest — testing tool for Javascript**
=============================
<a href="https://jestjs.io/docs/getting-started">Jest Testing Tool</span></a>

**Overview**
=============================
Jest is a JavaScript test runner that lets you access the DOM via jsdom. While jsdom is only an approximation of how the browser works, it is often good enough for testing React components. Jest provides a great iteration speed combined with powerful features like mocking modules and timers so you can have more control over how the code executes.


![](https://github.com/ijabir28/muallim/blob/main/UI%20Rough/jest_install.png)


**Example**
=============================
In this example, we will write a test case for the following module saved as `sum.js`:

`function sum(a, b)
 {`
  `return a + b;`
`}`

`module.exports = sum;`


Our test case will be in a file named sum.test.js for Jest to automatically pick it up as a test case for sum.js.

The contents of the file with the test case will be:

`const sum = require('./sum');`

`test('adds 1 + 2 to equal 3', () => {`
  `expect(sum(1, 2)).toBe(3);`
`});`
