Assignment1: Write a tutorial on ES modules and how it is connected with vit framework.

****1) Introduction: ****

Modern web applications are becoming larger and complex and more complex. in early JavaScript development, all code was written in a single file or multiple script tags, which made projects difficult to manage and maintain. 

To solve this problem, JavaScript introduced modules, which allow developers to split code into smaller, reusable parts. 

To modern module system in JavaScript is called ES Modules (ECMAScript Modules). These modules allow developers to export and import functionality between files. 

Modern development tools such as Vite use ES Modules to create faster and more efficient development environments. 


2) what are ES Modules? 

ES Modules (ESM) are the standard module system in JavaScript introduced in ES6 (ECMAScript 2015)

They allow developers to:

  * Organize code into separate files
  * Reuse code across different files
  * Make large applications easier to manage

example: 
  ``//creating file named math.js``

***

``export function add(a, b) {
  return a + b;
}``
   `//export makes the function available to other files`
   `//import allows another file to use that function`
``import { add } from './math.js';`

`console.log(add(2,3));``




3) Types of export in ES modules

There are two types of exports in Es modules.
a) Named export
b) Default export




4) Why ES modules are important?

Es modules provide many advantages:
a) Reuseability 
b) Maintainability
c) Better code organization 
d) Native browser support



5) What is Vite?

Vite is a morden frontend development tool created by Evan you.
Vite is used for building modern web applications quickly.

Features of Vite:

- Fast development server
- Instant updates using Hot Module replacement 
- Uses ES modules directly

Tradtional tools combine all Javascript before running the project but vite uses Native ES modules which makes development much faster.

6) How Vite uses ES modules?

Instead of combining everything first vite,

- Serves javascrip files as ES modules
- The browser loads only modules that are needed 
- when a file changes only that module reloads

this makes development extremely fast.

Workflow in Vite

- Developer writes codes using ES modules
- Vite serves files using native ES module imports
- Browser loads modules individually
- Changes update instantly 

9) Advantages of using ES modules with Vite

- Fast development 
- Efficient updates
- Modern javascript support 
- Easy project structure

10) Conclusion

ES modules are the modern way  of organizing js code. It allows developers to divide applications into  smaller reusable components using import and export statements.

The Vite framework makes powerful use of ES modules by serving them directly to the browser instead of combining them first. this makes the development faster. because of its simplicity and performance, Vite has become one of the most popular tools for modern web development.





  















 

