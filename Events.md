### Vefgreinar

1. [Section 7: Working with Events](https://www.javascripttutorial.net/javascript-dom/#:~:text=Section%207.%20Working%20with%20Events)
1. [Object handlers: handleEvent](https://javascript.info/introduction-browser-events#object-handlers-handleevent) 
1. [Event loop](https://dev.to/lydiahallie/javascript-visualized-event-loop-3dif)

<!--
1. [Introduction to Events](https://javascript.info/events) 
1. [Handling Events](https://eloquentjavascript.net/15_event.html)
-->

<!--
1. [Events](https://www.codeguage.com/courses/js/events-basics) _Basics, Event Objects, Event Propagation, Mouse Events, Keyboard Events_
1. [Callback](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/callback.md)
1. [AddEventListener (myndband)](https://www.youtube.com/watch?v=F3odgpghXzY&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=4)
1. [Using bind()](https://medium.com/@trekinbami/its-not-magic-using-bind-in-javascript-18834e95cd8e) og [myndband](https://www.youtube.com/watch?v=sxRnmKldiBs)
-->

---

### Kóðasýnidæmi
1. [Samanburður á Event Listeners](https://codepen.io/gunnith/pen/YzdVjJr)
1. [Event Listener (nánari útfærslur)](https://codepen.io/gunnith/pen/EKgoZy)
1. [Event Capture, Propagation and Bubbling](https://codepen.io/gunnith/pen/dyRZpYv) og [myndband](https://www.youtube.com/watch?v=F1anRyL37lE)
1. [Event Delegation  (Event listener á parent element)](https://codepen.io/gunnith/pen/MyjQbm?editors=1010)

---

### Lyklaborð

- [Keyboard events](https://javascript.info/keyboard-events)
- [Kóðasýnidæmi](https://github.com/GunnarThorunnarson/FORR3JS05DU/tree/master/Code/Lyklabord)
- [Object handlers: handleEvent](https://javascript.info/introduction-browser-events#object-handlers-handleevent) 

---

### Pointer Events (mús, touch og stylus á skjá)

Hægt er að nota [Developer tól](https://developer.chrome.com/docs/devtools/device-mode/#type) í vafra til að prófa touch virkni með einum fingri t.d. swipe (multitouch virkar ekki). Notaðu `Live Server` og [Local Port Forwarding í VS Code](https://code.visualstudio.com/docs/editor/port-forwarding) í tölvunni til að prófa touch virkni í síma (ath. vera loggaður á símanum líka á GitHub, notaðu live server og port 5500).

1. [Why you should be using Pointer events](https://medium.com/@_ric/why-you-should-be-using-pointer-events-5b1e68171bac)
   - [Kóðasýnidæmi úr grein](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Code/PointerEvents_1.html)
1. [MDN: Using Pointer Events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events/Using_Pointer_Events) _(tveir eða fleiri fingur samtímis)_

---
   
### Hnitin (x og y)
[clientX vs pageX vs offsetX](https://medium.com/@greenduckstudiogames/the-javascript-mouse-event-mystery-clientx-pagex-offsetx-explained-eccd8231fc81)

![Mynd](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Myndir/pageY_clientY_screenY.png)
- The screenY Property	The Screen area
- The clientY Property	The Window area
- The pageY Property	The Page (Document)
- The offsetY Property	The target Element (parent element), pointer’s position relative to the element that triggered the event.

