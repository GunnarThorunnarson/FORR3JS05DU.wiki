<!--
[What is the state of an app?](https://mfrachet.github.io/create-frontend-framework/state/intro.html#understanding-with-a-concrete-example)
-->

### DOM manipulation 

- Vefgrein: [State based UI vs. manual DOM manipulation](https://gomakethings.com/state-based-ui-vs.-manual-dom-manipulation/) 
- Kóðadæmi: [Manual DOM manipulation](https://codepen.io/cferdinandi/pen/yZgQyY)

---

### State-based UI
- Vefgrein: [State-based UI with JS](https://gomakethings.com/state-based-ui-with-vanilla-js/)
- Kóðadæmi: [State-based UI](https://codepen.io/cferdinandi/pen/exvbwP) 
- Kóðadæmi: [State-based UI with sanitize and localStorage](https://codepen.io/cferdinandi/pen/WPpPRJ)

State is data at a particular moment in time. It’s the present "state" of your data. You use JavaScript to build the DOM based on the current data state. Given our data, this is how the DOM should look. Then you render an updated layout.<br>

With a state-based UI approach we need three things:

1. A data object, where you store all of the data.	
	```JavaScript
	let data = {
		listItems: [
			'Veterinarian',
			'Beach Bum',
			'Web Developer'
		]};
	```
1. A template for how the UI should look based on different data states.
   - Use [template literals](https://gomakethings.com/template-literals-in-vanilla-js/) and [Ternary Operators](https://gomakethings.com/ternary-operators/)
1. A function to render the template into the DOM.
   - Don't use InnerHTML
<br>

**Note! Sanitize and cross-siting scripting** <br>
Whenever strings are converted to DOM (through whatever method) it has to be checked thoroughly to make sure they are safe. <br>
In general, converting strings to DOM is not a good idea. The better way is to us use `textContent` and `append` methods.

---



### Ítarefni: State-based UI component.
- Vefgrein: [How to create a state-based UI component](https://gomakethings.com/how-to-create-a-state-based-ui-component-with-vanilla-js/)
- Kóðadæmi: [State-based UI with template literal](https://codepen.io/cferdinandi/pen/ZEbvojj) 
- Kóðadæmi (ítarefni): [reusable state-based UI component](https://codepen.io/cferdinandi/pen/bGVaKGa)

---

<!--

### Ítarefni: Reactive state-based UI component.
- [Kóðadæmi](https://codepen.io/cferdinandi/pen/ExVoqjE)
- Vefgrein: [How to create a reactive state-based UI component with vanilla JS Proxies](https://gomakethings.com/how-to-create-a-reactive-state-based-ui-component-with-vanilla-js-proxies/)
	- Vefgrein: [How vanilla JS Proxies work](https://gomakethings.com/how-vanilla-js-proxies-work/)
	- Vefgrein: [How to detect changes to nested arrays and objects inside a Proxy](https://gomakethings.com/how-to-detect-changes-to-nested-arrays-and-objects-inside-a-proxy/)

-->

