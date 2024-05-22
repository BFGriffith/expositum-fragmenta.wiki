<h1 align="center"><code>JSDoc</code> 📑 JavaScript documentation generator</h1>

> `JSDoc` is an API documentation generator for JavaScript, similar to `Javadoc` or `phpDocumentor`. You add documentation comments directly to your source code, right alongside the code itself. The `JSDoc` tool will scan your source code and conveniently generate an HTML documentation website for you!
* easily automate JavaScript documentation of things like modules, namespaces, classes, methods, method parameters, etc.
* [`JSDoc` website](https://jsdoc.app)
* [`JSDoc` GitHub](https://github.com/jsdoc/jsdoc)
---
### `JSDoc` EXAMPLES:
* minimal simple description documentation:
```JavaScript
/** This is a description of the foo function. */
function foo() { … }
```
* or add more detailed tags…
```JavaScript
/**
 * Represents a book.
 * @constructor
 * @param {string} title - The title of the book.
 * @param {string} author - The author of the book.
 */
function Book(title, author) { … }
```