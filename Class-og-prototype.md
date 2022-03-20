### Prototype 
1. [A Beginner's Guide to JavaScript's Prototype](https://tylermcginnis.com/beginners-guide-to-javascript-prototype/)
1. [Prototypal Inheritance: Visualized](https://dev.to/lydiahallie/javascript-visualized-prototypal-inheritance-47co)

### Class
1. [Classes (myndband)](https://scrimba.com/c/cQnMDHD)
1. [Class basic syntax](https://javascript.info/class)
1. [Class inheritance](https://javascript.info/class-inheritance)
<!-- 
1. [Class (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
-->

---

### Æfingar

#### 1. Prentaðu út með console.log() nafnið Nonni
```javascript
	var family = {
			"parents": 
				{
				"fathers": [{"name":"Jakob"},{"name":"Nonni"}],
				"mothers":[{"name":"Rakel"},{"name":"Sara"}]
				}
		};
	console.log(family.parents.fathers[1].name);
	// console.log(family["parents"]["fathers"][1]["name"]);
```

#### 2. Object með aðferð.
1. Búðu til object sem geymir upplýsingar um þig; nafn, fæðingarár og tvö netföng. Notaðu gagnatag við hæfi.
1. Object á að innihalda aðferð sem skilar streng sem inniheldur nafn og aldur. Notaðu `Template literal`. 

#### 3. Prototype 
1. Búðu til smið (e. function constructor) `User` sem geymir nafn og netfang. 
1. Bættu við aðferð `getName` með prototype sem skilar nafni.
1. Búðu til object sem notar `User` smiðinn og birtu upplýsingarnar í `console.log()`.

**Fleiri æfingar væntanlegt!**

---

<!--
Fylgdu Beau Carnes í Scrimba myndböndunum [Learn modern JavaScript](https://scrimba.com/course/ges6) einnig á [youtube](https://youtu.be/PkZNo7MFNFg) <br>
Gerðu samhliða æfingarnar í freeCodeCamp [ES6](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/es6/)
:
1. Use class Syntax to Define a Constructor Function
1. Use getters and setters to Control Access to an Object
1. Create a Module Script (Understanding the Difference between import and require)
1. Use export to Share a Code Block
1. Reuse JavaScript Code Using import
1. Use * to Import Everything from a File
1. Create an Export Fallback with export default
1. Import a Default Export

_Slepptu síðustu 4 æfingunum um Promise_

-->

