## State Based UI 
Staða (state) eru gögn á ákveðnum tímapunkti, þe. núverandi staða á gögnunum þínum. Þú notar JavaScript til að búa til DOM (HTML & CSS) byggt á núverandi gagnastöðu. Út frá gögnum þá á DOM að líta ákveðið út. Síðan er uppsetning (layout) uppfærð (render) í html.
Sjá nánar [State based UI vs. manual DOM manipulation](https://gomakethings.com/state-based-ui-vs.-manual-dom-manipulation/) ásamt [kóðadæmi](https://codepen.io/cferdinandi/pen/yZgQyY).

Með state-based UI nálgun þurfum við þrjá hluti:


1. Data object, þar sem við geymum gögnin okkar. Ath. gera skal ráð fyrir að gögnin geta breyst (dynamískt).
   ```JavaScript
   let data = {
      listItems: [ 'Veterinarian', 'Beach Bum', 'Web Developer' ];
   };
   ```
1. Template þ.e. hvernig viðmót (UI) á að líta út byggt á mismunandi stöðu gagna. Template er fall sem vinnur með gögn og skilar markup streng.
1. Fall til að rendera template í DOM (html síðu).

> Ítarefni: [How to create a state-based UI component](https://gomakethings.com/how-to-create-a-state-based-ui-component-with-vanilla-js/) 

---

## Sýnidæmi

### 1. String concatenation + innerHTML  

```JavaScript
// Data
const headingText = 'I am a heading!';
// Template
const markup = '<div><h1>' + headingText + '</h1></div>';
// Render
document.body.innerHTML = markup;
```
> Ath. Þegar unnið er með InnerHTML og inntak frá notanda þá þarf að koma í veg fyrir XSS árásir með nota sanitizer fall eins og [DOMPurify](https://github.com/cure53/DOMPurify). 
<br>

---

### 2. [Template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) + innerHTML 

```JavaScript
// Data
const headingText = 'I am a heading!';
// Template
const markup = `
    <div>
        <h1>${headingText}</h1>
    </div>
`;
// Render
document.body.innerHTML = markup;
```
---

### 3. Nested Template literals + [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) + [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join#:~:text=The%20join()%20method%20creates,returned%20without%20using%20the%20separator.) + innerHTML

```JavaScript
// Data
const dogs = [
    { name: 'Snickers', age: 2 },
    { name: 'Hugo', age: 8 },
    { name: 'Sunny', age: 1 }
];

// Template
// Array.map býr til array, Array.join býr til streng úr items í array og tengir þá saman í einn streng. 
const markup = `<ul class="dogs">${dogs.map(dog => `<li>${dog.name} is ${dog.age * 7}</li>`).join('')}</ul>`; 

// Render
document.body.innerHTML = markup;
```
> Sjá nánar [.join()](https://www.javascripttutorial.net/javascript-array-join/) og [Templating html with template strings](https://wesbos.com/template-strings-html/)

---

### 4. Template literals + map + [Ternary](https://gomakethings.com/ternary-operators/) + innerHTML

Það er ekki hægt að nota `if` í template literals en það er hægt að nota `ternary`. <br>

```JavaScript
// Data
let wizards = ['Hermione', 'Neville', 'Gandalf', 'Radagast'];

// State
let showHeading = true;

// Template
let markup = `
  ${showHeading ? '<h1>Awesome Wizards</h1>' : ''}
  <ul>${wizards.map( wizard => { return `<li>${wizard}</li>`; } ).join('')}</ul>
`;

// Render    
document.body.innerHTML = markup;
```

---

### 5. Template literal + data object + function + innerHTML

```JavaScript
// Data
const person = {
    name: 'Gunnar',
    position: 'teacher',
    courses: ['JS', 'HTML', 'CSS']
};

// Template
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

// Render
document.body.innerHTML = markup;
```

---

### 6. createElement + append

```JavaScript
// Data
const headingText = 'I am a heading!';

// Template
const container = document.createElement('div');
const heading = document.createElement('h1');
const content = document.createTextNode(headingText);
heading.append(content);
container.append(heading);

// Render
document.body.append(container);
```
> Sjá einnig [append vs appendChild](https://dev.to/prof3ssorst3v3/dom-methods-append-vs-appendchild-1lf3)

---

### 7. createElement API + template literal + map 

```JavaScript
// Data 
let data = { products: [ { item: 'Vara 1', price: 1000 }, { item: 'Vara 2',  price: 9000 } ] };

// Template 
function template(data){
    let ulNode = document.createElement('ul');
    let nodes = data.map(obj => {
    	let li = document.createElement('li');
    	li.textContent = `${obj.item}: ${obj.price} kr.`;
    	return li;
    });
    ulNode.append(...nodes); // Bætum li við ul með append og spread syntax (turns array into a list of arguments)
    return ulNode;
}
let tmpl = template(data.products);

// Render
document.body.append(tmpl); // Birtum lista í html.
```
> Sjá nánar [Rest parameters and spread syntax](https://javascript.info/rest-parameters-spread#spread-syntax)

---

### 8. DocumentFragment 

Hægt er að nota document fragments (sem eyðist eftir notkun) í stað þess að búa til div element sem ílát (e. container).

```JavaScript
// Data
let fruits = ['Apple', 'Orange', 'Banana', 'Melon'];

// Template
let fragment = new DocumentFragment() // document.createDocumentFragment();
fruits.forEach(function (fruit) {
  let li = document.createElement('li');
  li.textContent = fruit;
  fragment.append(li);
})

// Render
document.body.prepend(fragment);

```
> Sjá nánar [DocumentFragment](https://www.javascripttutorial.net/javascript-dom/javascript-documentfragment/)

---



<!-- 

[State-based UI with JS](https://gomakethings.com/state-based-ui-with-vanilla-js/) 

#### Sanitize and cross-siting scripting
Whenever strings are converted to DOM (through whatever method) it has to be checked thoroughly to make sure they are safe. 
In general, converting strings to DOM is not a good idea. The better way is to us use `textContent` and `append` methods.
-->
