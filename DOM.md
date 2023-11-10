
**DOM** stands for Document Object Model and is a programming interface that allows us to create, change or remove elements (like html and text) from the document. Usually we add/remove CSS classes with JavaScript, not modify their CSS rules, but that’s also possible. We can also add **events** to elements to make our page more dynamic. 

1. What is the DOM?
1. How do you target the nodes you want to work with?
1. How do you create, add, remove and altern an element in the DOM?
1. What does a `nodelist` contain?

---

### DOM tré  

1. [BOM](https://javascript.info/browser-environment)
1. [DOM and CSSOM trees](https://web.dev/critical-rendering-path-constructing-the-object-model/)
1. Yfirlit yfir [DOM nodes og elements](https://javascript.info/basic-dom-node-properties): 
   1. [Node](https://developer.mozilla.org/en-US/docs/Web/API/Node) _“abstract” class, serving as a base for DOM nodes. Provides common DOM node properties._
   1. [Element](https://developer.mozilla.org/en-US/docs/Web/API/Element) _base class for DOM elements (HTML, XML, SVG). Provides generic element methods._
   1. [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) _basic class for all HTML elements. Provides common HTML element methods._
1. [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) (live and static) and [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection)

![DOM Tree](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Myndir/DOMTree.png)

---

<!--

### Algengar DOM aðferðir til að velja.

| Aðferð |  Skilar | Athugasemd | 
| --- | --- | --- | 
| [document.getElementById("id")](https://javascriptbook.com/code/c05/get-element-by-id.html) |  stak  | hraðvirkust | 
| [Element.querySelector("CSS")](https://javascriptbook.com/code/c05/query-selector.html) |  stak  | skilar fyrsta staki sem hún finnur sem passar við CSS selector | 
| Element.querySelectorAll("CSS") |  static NodeList  | skilar öllum stökum sem passa við CSS selector | 
| Element.getElementsByClassName <br> *.getElementsByTagName| HTML Collection  | skilar öllum stökum  | 
|  |  |  |  

### Algengar DOM aðferðir til að lesa/skrifa/breyta/eyða.

| Aðferð |  demo | athugasemd | kóðasýnidæmi | 
| --- | --- | --- | --- | 
| Node.nodeValue | `node.firstChild.nodeValue;`  | vinnur með texta, firstChild vísar á textann |  [kóði](https://javascriptbook.com/code/c05/node-value.html) |  
|  |  |  |  |  
|  |  |  |  |  

### Algengar DOM aðferðir til að vinna með CSS og attribute.

| Aðferð |  Skilar | Athugasemd | 
| --- | --- | --- | 

---

-->

### DOM vefgreinar og myndbönd

1. Myndbönd
   1. [Selecting & Changing Website Elements (DOM manipulation)](https://www.youtube.com/watch?v=eaLKqoB9Fu0&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=1)
   1. [CSS styles in JavaScript (setting and getting) ](https://www.youtube.com/watch?v=z_mSgK-6pOQ&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=2)
   1. [DOM Nodes](https://www.youtube.com/watch?v=BWVoPxob5DU&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=5)
1. Vefgreinar
   1. [Intro to DOM](https://www.freecodecamp.org/news/what-is-the-dom-document-object-model-meaning-in-javascript/)
   1. [7 Methods That Aid DOM Manipulation](https://dev.to/desoga/7-javascript-methods-that-aids-dom-manipulation-kkj)
   1. [innerHTML vs createElement](https://www.javascripttutorial.net/javascript-dom/javascript-innerhtml-vs-createelement/) 
   1. [DOM](https://javascript.info/document) _ítarlegt_
   1. [Mastering DOM manipulation with vanilla JavaScript](https://phuoc.ng/collection/html-dom/)

<!--
   1. [Samanburður á DOM Selectors](https://dev.to/wlytle/performance-tradeoffs-of-queryselector-and-queryselectorall-1074)

-->

<!--

---

### DOM æfingar

#### 1. Að velja eitt element 
_getElementById() og querySelector()_

Notaðu querySelector() til að velja málsgreinina ``` <p>Gleðileg Jól!</p> ``` sem er í html. Lestu strenginn "Gleðileg Jól!" með `textContent` og birtu í console.

---

#### 2. Að velja mörg element og DOM aðgerðir
_querySelectorAll(), NodeList (live/static) og HTMLCollection (live)_
_style, setAttribute (hasAttribute, deleteAttribute), classList.add_

```HTML
    <ul>
        <li class="hot">figs</li>
        <li>nuts</li>
        <li class="hot">honey</li>
        <li>balsamic vinegar</li>
   </ul>
```

1. Notaðu QuerySelectorAll() til að velja öll item sem innihalda class="hot" og birtu textann með textContent í console.
1. Litaðu texta í `li` items sem innihalda class rauðan með _style_ eða _setAttribute_ aðferð í JavaScript (ekki CSS).
1. Breyttu honey í sugar.

---

#### 3. DOM Manipulation

_createElement, createTextNode, textContent()_ <br>
_append(), prepend(), appendChild(), after(), before(), insertAfter(), insertBefore()_

1. Notaður document.createElement() til að búa til raðaðan lista `<ol>` með þrjú `<li>` items ásamt einhverjum texta. 
1. `<li>` á að vera með rómverskum tölum.
1. Settu þetta yfir í html (ekki nota innerHTML).

Pæling: Hvað gerir OuterHTML?


-->