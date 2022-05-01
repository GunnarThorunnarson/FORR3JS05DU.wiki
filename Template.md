## Sýnidæmi

### 1. String concatenation + innerHTML  

```JavaScript
const headingText = 'I am a heading!';
const markup = '<div><h1>' + headingText + '</h1></div>';

// eða ...

const markup = 
  '<div>' +
    '<h1>' + headingText + '</h1>' +
  '</div>';

document.body.innerHTML = markup;
```
**Ath.** Þegar unnið er með InnerHTML og inntak frá notanda þá þarf að koma í veg fyrir XSS árásir með nota sanitizer fall eins og [DOMPurify](https://github.com/cure53/DOMPurify). 
<br>

---

### 2. [Template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) + innerHTML 

```JavaScript
const headingText = 'I am a heading!';
const markup = `
    <div>
        <h1> ${headingText} </h1>
    </div>
`;

document.body.innerHTML = markup;
```
---

### 3. Nested Template literals + [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) + [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join#:~:text=The%20join()%20method%20creates,returned%20without%20using%20the%20separator.) + innerHTML

```JavaScript
const dogs = [
    { name: 'Snickers', age: 2 },
    { name: 'Hugo', age: 8 },
    { name: 'Sunny', age: 1 }
];

/*  
  map skilar fylki. 
  join aðferð býr til streng úr stökum í fylki. 
*/
const markup = `
    <ul class="dogs">
        ${dogs.map(dog => `<li> ${dog.name} is ${dog.age * 7} </li>`).join('')}
    </ul>
`;

document.body.innerHTML = markup;
```
Sjá nánari kóðaskýringar á  [.join()](https://www.javascripttutorial.net/javascript-array-join/) og [Templating html with template strings](https://wesbos.com/template-strings-html/)

---

### 4. Template literals + map + [Ternary](https://gomakethings.com/ternary-operators/) + innerHTML



Það er ekki hægt að nota `if` í template literals en það er hægt að nota `ternary`. <br>


```JavaScript
let wizards = ['Hermione', 'Neville', 'Gandalf', 'Radagast'];
let showHeading = true;
let markup = `
    ${showHeading ? '<h1>Awesome Wizards</h1>' : ''}
	<ul>
		${wizards.map( wizard => { return `<li>${wizard}</li>`; } ).join('')}
    </ul>
`;
    
document.body.innerHTML = markup;
```

---

### 5. Template literal + data object + function + innerHTML

```JavaScript

const person = {
    name: 'Gunnar',
    position: 'teacher',
    courses: ['JS', 'HTML', 'CSS']
}

const markup = `
 <div class="person">
    <h3>${person.name}</h3>
    <p>${person.position}</p>
    <ul>
        ${tempList(person.courses)}
    </ul>
 </div>
`;

function tempList(arr) {
    return arr.map( item => { return `<li>${item}</li>`; } ).join('');
}

document.body.innerHTML = markup;
```

---

### 6. createElement + append

```JavaScript
const headingText = 'I am a heading!';
const container = document.createElement('div');
const heading = document.createElement('h1');
const content = document.createTextNode(headingText)

heading.append(content);
container.append(heading);
document.body.append(container);
```
Sjá einnig [append vs appendChild](https://dev.to/prof3ssorst3v3/dom-methods-append-vs-appendchild-1lf3)

---

### 7. createElement API + template literal + map 

```JavaScript

// Data object
let data = {
	products: [ { item: 'Vara 1', price: 1000 }, { item: 'Vara 2',  price: 9000 } ]
};

// data er array með item og price
function template(data){
    let ulNode = document.createElement('ul');
    let nodes = data.map(obj => {
    	let li = document.createElement('li');
    	li.textContent = `${obj.item}: ${obj.price} kr.`;
    	return li;
    });
    ulNode.append(...nodes) // Bætum li við ul með append og spread syntax.
    document.body.append(ulNode); // Birtum lista í html.
}
template(data.products);
```
Sjá nánar [Rest parameters and spread syntax](https://javascript.info/rest-parameters-spread#spread-syntax)

---

### 8. DocumentFragment 

Hægt er að nota document fragments (sem eyðist eftir notkun) í stað þess að búa til div element sem ílát (e. container).

```JavaScript
let fruits = ['Apple', 'Orange', 'Banana', 'Melon']
let fragment = new DocumentFragment() // document.createDocumentFragment();

fruits.forEach(function (fruit) {
  let li = document.createElement('li')
  li.textContent = fruit
  fragment.append(li)
})

document.body.prepend(fragment);

```
Sjá nánar [DocumentFragment](https://www.javascripttutorial.net/javascript-dom/javascript-documentfragment/)

---

## State-Based UI 

1. [State based UI vs. manual DOM manipulation](https://gomakethings.com/state-based-ui-vs.-manual-dom-manipulation/)  og [kóðadæmi](https://codepen.io/cferdinandi/pen/yZgQyY)
1. [State-based UI with JS](https://gomakethings.com/state-based-ui-with-vanilla-js/) og [kóðadæmi](https://codepen.io/cferdinandi/pen/exvbwP) 

Staða (state) eru gögn á ákveðnum tímapunkti, þe. núverandi staða á gögnunum þínum. Þú notar JavaScript til að búa til DOM byggt á núverandi gagnastöðu. Út frá gögnum þá á DOM að líta ákveðið út. Síðan er Uppfært (render) uppsetning (layout) í html.

#### Með state-based UI nálgun þurfum við þrjá hluti:

1. Data object, þar sem við geymum gögnin okkar.	
	```JavaScript
	let data = {
		listItems: [
			'Veterinarian',
			'Beach Bum',
			'Web Developer'
		]};
	```
1. Template þ.e. hvernig viðmót(UI) er byggt á mismunandi stöðu gagna. Notaðu [template literals](https://gomakethings.com/template-literals-in-vanilla-js/) aog [Ternary Operators](https://gomakethings.com/ternary-operators/)
1. Fall til að rendera template í DOM (html síðu), fara skal með gát með notkun á `InnerHTML` aðferðinni.

#### Sanitize and cross-siting scripting
Whenever strings are converted to DOM (through whatever method) it has to be checked thoroughly to make sure they are safe. 
In general, converting strings to DOM is not a good idea. The better way is to us use `textContent` and `append` methods.

_Ítarefni: [How to create a state-based UI component](https://gomakethings.com/how-to-create-a-state-based-ui-component-with-vanilla-js/)_


---

<!--
<br>

# Ítarefni

## Template engines

- [What's a template?](https://mfrachet.github.io/create-frontend-framework/templating/intro.html#template-in-vuejs)
- [Web Components Crash Course (Templates)](https://medium.com/javascript-in-plain-english/web-components-crash-course-b0a2feb11be1)

---
## [Tagged templates](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#Taggedtemplates)

Tags allow you to parse template literals with a function. 

1.  make a function
1.  put the name of function in front of the string you want to run against.

```JavaScript
/* The first argument of a tag function contains an array of string values. The remaining arguments are related to the expressions. 
The tag function can then perform whatever operations on these arguments you wish, ex. return the manipulated string.
*/
const div = (strings, ...args) =>
  strings.reduce(
    (acc, currentString, index) => acc + currentString + (args[index] || ""),
    ""
  );

const firstName = "Marvin";
const lastName = "Frachet";

const template = div`Hello ${firstName} ${lastName} !`;
console.log(template); // prints `Hello Marvin Frachet !`
```

Tagged templates allow developers to create a domain specific language (DSL) that let users only have to worry about writing a string while the library authors deal with the rest


---

## [&lt;template&gt;](https://javascript.info/template-element) 

&lt;template&gt; allows you to keep content that’s not rendered but will be used in JavaScript later on.

A built-in &lt;template&gt; element serves as a storage for HTML markup templates. The browser ignores it contents, only checks for syntax validity, but we can access and use it in JavaScript, to create other elements.

Í index.html skrá:

```html
<body>

<template id="tmpl">
    <div class="message">Hello, world!</div>
 </template>    

</body>
```

Í app.js skrá:

```JavaScript
  // create fragment to hold template
  const fragment = document.createDocumentFragment();
  // Clone the template content to reuse it.
  fragment.append(tmpl.content.cloneNode(true));
  // render tempkate to html
  document.body.append(fragment);
```

---

## JavaScript Templates söfn
- [Mustache (simple)](https://mustache.github.io/)
- [Handlebars (complex)](https://handlebarsjs.com/)

---
-->