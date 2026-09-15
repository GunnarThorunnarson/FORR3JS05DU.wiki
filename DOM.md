DOM stendur fyrir Document Object Model og er forritunarviðmót sem gerir okkur kleift að búa til, breyta eða fjarlægja stak (e. element) eins og html og texta úr skjalinu (vefsíðu). Venjulega bætum við eða fjarlægjum CSS klasa með JavaScript, við breytum ekki CSS reglum en það er líka mögulegt. 

1. [Browser environment](https://javascript.info/browser-environment)
1. [JavaScript DOM (með quiz)](https://www.javascripttutorial.net/javascript-dom/) _(Section 1 - 6)_

<!-- 
- [How the DOM and Events Work](https://www.freecodecamp.org/news/javascript-in-the-browser-dom-and-events/) _vefgrein_
- [javascript.info: DOM](https://javascript.info/document)
- [DOM tré](https://www.yout-ube.com/watch?v=BWVoPxob5DU&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=5) _myndband_ 
-->

---

### DOM tré  

1. [DOM og CSSOM tré](https://web.dev/critical-rendering-path-constructing-the-object-model/)
1. DOM nodes og elements: 
   1. [Node](https://developer.mozilla.org/en-US/docs/Web/API/Node) _“abstract” class, serving as a base for DOM nodes. Provides common DOM node properties._
   1. [Element](https://developer.mozilla.org/en-US/docs/Web/API/Element) _base class for DOM elements (HTML, XML, SVG). Provides generic element methods._
   1. [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) _basic class for all HTML elements. Provides common HTML element methods._

<img src="https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Myndir/DOMTree.png" width="60%" height="100%">


<!-- yfir [DOM nodes og elements](https://javascript.info/basic-dom-node-properties) -->

---

### NodeList og HTMLCollection

- Bæði [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) (live and static) og [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection) eru safn (e. collection) af nodes. 
- NodeList getur innihaldið öll nodes (element, attribute, text, document, comment osfrv). 
- HTMLCollection inniheldur aðeins HTML elements (tags)
- Nodelist og HTMLCollection hafa mismunandi aðferðir sem hægt er að nota. Við getum td. ekki notað t.d. push/pop/splice/filter og fleiri array aðferðir þar sem þetta eru ekki fylki.
- NodeList objects eru static eða live
	- live:    		safn er uppfært ef það eru breytingar í DOM.
	- static:		safn er **ekki** uppfært dýnamískt ef það eru breytingar í DOM.
	- Öll HTMLCollections eru live
    ```JavaScript
    document.querySelectorAll()  // Static NodeList
    document.getElementsByTagName()  // HTMLCollection
    document.getElementsByClassName()  // HTMLCollection
    ```			
  <details>
  <summary>Sýnidæmi: Static NodeList</summary>

  ```HTML
  <main id="container">
      <div></div>
      <div></div>
      <div></div>
  </main>
  ```
  ```JavaScript
  let list = document.querySelectorAll('div');	
  let newDiv = document.createElement('div');
  document.getElementById('container').appendChild(newDiv);
  console.log(list.length); // 3
  ```
  </details>
	
---


### Æfingaverkefni
- [Simple Todo List](https://courses.webdevsimplified.com/view/courses/javascript-simplified-beginner/521736-Basic-DOM/1510717-43-Simple-Todo-List) _(myndband)_ 
- [30 Day JS Coding Challenge](https://github.com/GunnarThorunnarson/FORR3JS05DU/wiki/JavaScript30)


<!--
> [Todo App From Start To Finish](https://codingthesmartway.com/building-a-vanilla-javascript-todo-app-from-start-to-finish-ep-1-introduction-project-setup/) _(5 myndbönd)_ 
-->