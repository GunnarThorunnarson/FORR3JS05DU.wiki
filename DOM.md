
**DOM** stands for Document Object Model and is a programming interface that allows us to create, change or remove elements (like html and text) from the document. Usually we add/remove CSS classes with JavaScript, not modify their CSS rules, but that’s also possible. We can also add **events** to elements to make our page more dynamic. 

1. What is the DOM?
1. How do you target the nodes you want to work with?
1. How do you create an element in the DOM?
1. How do you add an element to the DOM?
1. How do you remove an element from the DOM?
1. How can you alter an element in the DOM?
1. When adding text to a DOM element, should you use textContent or innerHTML? Why?
1. What does a `nodelist` contain?

---

#### DOM tré  

1. [BOM](https://javascript.info/browser-environment)
1. [DOM and CSSOM trees](https://web.dev/critical-rendering-path-constructing-the-object-model/)
1. Yfirlit yfir [DOM nodes og elements](https://javascript.info/basic-dom-node-properties): 
   1. [Node](https://developer.mozilla.org/en-US/docs/Web/API/Node) _“abstract” class, serving as a base for DOM nodes. Provides common DOM node properties._
   1. [Element](https://developer.mozilla.org/en-US/docs/Web/API/Element) _base class for DOM elements (HTML, XML, SVG). Provides generic element methods._
   1. [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) _basic class for all HTML elements. Provides common HTML element methods._
1. [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) (live and static) og [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection)

![DOM Tree](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Myndir/DOMTree.png)

---

#### Vefgreinar og myndbönd

1. [Intro to DOM](https://www.freecodecamp.org/news/what-is-the-dom-document-object-model-meaning-in-javascript/)
   1. How to Select Elements in the Document.
   1. How to Add Elements to the Document.
   1. How to Use the Style Property to Change Inline CSS Styles.
1. Beau (myndbönd)
   1. [Selecting & Changing Website Elements (DOM manipulation)](https://www.youtube.com/watch?v=eaLKqoB9Fu0&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=1)
   1. [CSS styles in JavaScript (setting and getting) ](https://www.youtube.com/watch?v=z_mSgK-6pOQ&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=2)
   1. [DOM Nodes](https://www.youtube.com/watch?v=BWVoPxob5DU&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=5)
1. [Methods That Aid DOM Manipulation](https://dev.to/desoga/7-javascript-methods-that-aids-dom-manipulation-kkj)
1. [innerHTML vs createElement](https://www.javascripttutorial.net/javascript-dom/javascript-innerhtml-vs-createelement/) 
1. _Ítarefni: [DOM](https://javascript.info/document)_
<!--
1. Ítarefni (myndbönd): [Part 1, _selectors_](https://www.youtube.com/watch?v=0ik6X4DJKCc&list=PLillGF-RfqbYE6Ik_EuXA2iZFcE082B3s&index=1) og [Part 2, _traversing & create element_](https://www.youtube.com/watch?v=mPd2aJXCZ2g&list=PLillGF-RfqbYE6Ik_EuXA2iZFcE082B3s&index=2)
-->