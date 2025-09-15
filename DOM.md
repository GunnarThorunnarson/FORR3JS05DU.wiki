**DOM** stendur fyrir Document Object Model og er forritunarviðmót sem gerir okkur kleift að búa til, breyta eða fjarlægja stak (e. element) eins og html og texta úr skjalinu (vefsíðu). Venjulega bætum við eða fjarlægjum CSS klasa með JavaScript, við breytum ekki CSS reglum en það er líka mögulegt. 

- [How the DOM and Events Work](https://www.freecodecamp.org/news/javascript-in-the-browser-dom-and-events/) _vefgrein_
- [DOM tré](https://www.yout-ube.com/watch?v=BWVoPxob5DU&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=5) _myndband_

---

### DOM tré  


1. [BOM](https://javascript.info/browser-environment)
1. [DOM and CSSOM trees](https://web.dev/critical-rendering-path-constructing-the-object-model/)
1. Yfirlit yfir [DOM nodes og elements](https://javascript.info/basic-dom-node-properties): 
   1. [Node](https://developer.mozilla.org/en-US/docs/Web/API/Node) _“abstract” class, serving as a base for DOM nodes. Provides common DOM node properties._
   1. [Element](https://developer.mozilla.org/en-US/docs/Web/API/Element) _base class for DOM elements (HTML, XML, SVG). Provides generic element methods._
   1. [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) _basic class for all HTML elements. Provides common HTML element methods._


![DOM Tree](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Myndir/DOMTree.png)

---

#### NodeList og HTMLCollection

[NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) (live and static) and [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection)

- Bæði NodeList og HTMLCollection eru safn of nodes. 
- NodeList getur innihaldið öll nodes (element, attribute, text, document, comment osfrv). 
- HTMLCollection inniheldur aðeins HTML elements (tags)
- Nodelist og HTMLCollection hafa mismunandi aðferðir sem hægt er að nota. Við getum td. ekki notað t.d. push/pop/splice/filter og fleiri array aðferðir þar sem þetta eru ekki fylki.
- NodeList objects eru static eða live
	- live:    		Breytingar í DOM er uppfært sjálfvirkt og aðgengilegt í safni (e. collection).
	- static:		Breytingar í DOM hefur ekki áhrif á innihald í safni.
	- Öll HTMLCollections eru live
- Ef þú villt ávallt ítra yfir uppfært DOM þá notar þú Live NodeList eða HTMLCollection. 


```JavaScript
document.querySelectorAll()				// Static NodeList
document.getElementsByTagName()			// HTMLCollection
document.getElementsByClassName()		// HTMLCollection
document.getElementsByName()			// live NodeList
```			
		
<br>

> _Ítarefni:_ [javascript.info: DOM](https://javascript.info/document)


<!--
1. **síða liggur niðri** [Mastering DOM manipulation](https://phuoc.ng/collection/html-dom/) _(kóðasýnidæmi)_ https://github.com/phuocng/html-dom

1. [Codeguage: HTML DOM](https://www.codeguage.com/courses/js/html-dom-introduction) _Basics, Nodes, Elements, Attributes, Selecting Elements_

1. Myndbönd
   1. [Selecting & Changing Website Elements (DOM manipulation)](https://www.youtube.com/watch?v=eaLKqoB9Fu0&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=1)
   1. [CSS styles in JavaScript (setting and getting) ](https://www.youtube.com/watch?v=z_mSgK-6pOQ&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=2)
1. Vefgreinar 
   1. [Intro to DOM](https://www.freecodecamp.org/news/what-is-the-dom-document-object-model-meaning-in-javascript/)
   1. [7 Methods That Aid DOM Manipulation](https://dev.to/desoga/7-javascript-methods-that-aids-dom-manipulation-kkj)
   1. [innerHTML vs createElement](https://www.javascripttutorial.net/javascript-dom/javascript-innerhtml-vs-createelement/) 
   1. [Samanburður á DOM Selectors](https://dev.to/wlytle/performance-tradeoffs-of-queryselector-and-queryselectorall-1074)
-->
