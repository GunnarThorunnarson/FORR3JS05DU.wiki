
1. [Callback](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/callback.md)
1. [Intro to events](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Events) og [Event API](https://developer.mozilla.org/en-US/docs/Web/API/Event) 
1. [AddEventListener (myndband)](https://www.youtube.com/watch?v=F3odgpghXzY&list=PLWKjhJtqVAbllLK6r2dnGjUVWB_cFNcuO&index=4)
1. [JavaScript Visualized: Event Loop](https://dev.to/lydiahallie/javascript-visualized-event-loop-3dif)
1. [Using bind()](https://medium.com/@trekinbami/its-not-magic-using-bind-in-javascript-18834e95cd8e) og [myndband](https://www.youtube.com/watch?v=sxRnmKldiBs)

<!--  
1. [Working with Events](https://www.javascripttutorial.net/javascript-dom/javascript-events/)
- [Desktop mouse and keyboard controls](https://developer.mozilla.org/en-US/docs/Games/Techniques/Control_mechanisms/Desktop_with_mouse_and_keyboard)
- [Call Stack & Event Loop](http://latentflip.com/loupe/?code=JC5vbignYnV0dG9uJywgJ2NsaWNrJywgZnVuY3Rpb24oKSB7CiAgICAgICBjb25zb2xlLmxvZygnWW91IGNsaWNrZWQgdGhlIGJ1dHRvbiEnKTsgICAgCn0pOwoK!!!PGJ1dHRvbj5DbGljayBtZSE8L2J1dHRvbj4%3D) 

-->


#### Kóðasýnidæmi
1. [Samanburður á Event Listeners](https://codepen.io/gunnith/pen/YzdVjJr)
1. [Event Listener (nánari útfærslur)](https://codepen.io/gunnith/pen/EKgoZy)
1. [Event Capture, Propagation and Bubbling](https://codepen.io/gunnith/pen/dyRZpYv) og [myndband](https://www.youtube.com/watch?v=F1anRyL37lE)
1. [Event Delegation  (Event listener á parent element)](https://codepen.io/gunnith/pen/MyjQbm?editors=1010)
1. [Handling Events](https://eloquentjavascript.net/15_event.html#c_+CJF+cvKTm)
1. [Keyboard Events](https://www.freecodecamp.org/news/javascript-keycode-list-keypress-event-key-codes/) og [kóðadæmi](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Code/Leikjagerd/keyboard.html)

---

<!--

#### Stýringar

1. [Touch Events](https://developer.mozilla.org/en-US/docs/Web/API/Touch_events), [tutorial](https://www.codeguage.com/courses/js/touch-events-basics) og [swipe kóðadæmi](https://youtu.be/D74Z_0I0CUk?t=286)

--> 

<!--
1. [Device Orientation Events](https://developer.mozilla.org/en-US/docs/Web/API/Device_orientation_events), [sýnidæmi (grein)](https://marmelab.com/blog/2020/02/05/getting-the-ball-rolling-with-devicemotion.html) og [live demo](https://gunnarthorunnarson.github.io/FORR3JS05DU/sensors/devicemotion.html). Iphone þarf [permission](https://leemartin.dev/how-to-request-device-motion-and-orientation-permission-in-ios-13-74fc9d6cd140)
-->

<!--
- event.code === "KeyA"  skilar code value of the physical keyreference, the ASCII value, it is the same for small letters and capitals,  virkar fyrir öll keyboad layout, gott fyrir WASD leikjastjórnun.
- event.key === "A" is for actual char letter (value),  afhverju er það heppilegra fyrir arrow keys.
-->
<br>

Hægt er að prófa touch virkni með [Developer tól](https://developer.chrome.com/docs/devtools/device-mode/#type) í vafra eða [með síma (android) tengdan við tölvu með VSCode](https://youtu.be/TaPdgj8mucI?t=213).

<!--
Til að nota devicemotion event þá þarf vefsíðan að vera hýst á **https** server td. á Github.com eða localhost með https t.d. _Live Server extension_ í VSCode, sjá [Enabling HTTPS for Live Server](https://graceydev.hashnode.dev/enabling-https-for-live-server-visual-studio-code-extension) eða [myndband](https://www.youtube.com/watch?v=v4jgr0ppw8Q).
-->

<!--

### Touch
Notaðu [Developer tól](https://developer.chrome.com/docs/devtools/device-mode/#type) í vafra til að prófa **touch** virkni í tölvu (multitouch virkar ekki). <br> 
Til að prófa touch virkni í síma þá er hægt að tengja símann við Live Server í VSCode og vinna þannig beint á símann, sjá [myndband](https://www.youtube.com/watch?v=TaPdgj8mucI&ab_channel=WebDevSimplified). Einnig er hægt að láta public Github repository hýsa kóðann (mundu að breyta aftur í private). 


1. [Touch Events](https://developer.mozilla.org/en-US/docs/Web/API/Touch_events).
1. [JavaScript Touch Events](https://www.codeguage.com/courses/js/touch-events-introduction) (ítarlegt)
1. [Mobile touch controls](https://developer.mozilla.org/en-US/docs/Games/Techniques/Control_mechanisms/Mobile_touch) (Pure JavaScript approach) og [demo](https://end3r.github.io/JavaScript-Game-Controls/)
1. [Touch í 2d leik](https://youtu.be/D74Z_0I0CUk?t=286) (myndband) _touchstart, touchmove, touchend, swipe direction._
1. [Learn Touch Events In 17 Minutes](https://www.youtube.com/watch?v=TaPdgj8mucI&ab_channel=WebDevSimplified) (myndband) _multitouch, tengja Android við VSCode með Live server_
1. [Touch Events, Elequent JS](https://eloquentjavascript.net/15_event.html#i_jF9QgltzXD)  (kóðadæmi) _multitouch_

-->

<!--
- [Sjá nánar main.js kóða](https://github.com/chriscourses/HTML5-Canvas-and-JavaScript-Games-for-Beginners)
- [Interacting with The Canvas](https://youtu.be/vxljFhP2krI?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL&t=1) _mús_
-->

<!-- 
  1. Hægt er að láta Github hýsa kóðann og nota Git (push/pull), public, pínu slow update.
  1. Live Server extension í VSCode: [How to use VS Code Live Server Local Host on Mobile phone](https://medium.com/@pavankapoor31/how-to-use-vs-code-live-server-local-host-on-mobile-phone-8b38a62117d2), sími og tölva þurfa bæði að vera á sama private network
  1. tengja með usb snúru, ADB Reverse socket  
  1. [Touch emulator](http://hammerjs.github.io/touch-emulator/) _multitouch events (td. pinch)._ 
-->


<!--
### Æfingar 

1. Stýrðu Pacman object með lyklaborði í Canvas í 4 áttir (norður, suður, vestur, austur) 
1. Notaðu touch til að ákveða í hvaða átt PacMan á að fara. (x og y hnit.)
-->

<!-- 1. og á ská (NV, NA, SV ,SA) -->

<!-- 1. Láttu Ghost objects birtast random á skjá. -->
<!-- 1. Ghosts hverfa af skjá í Canvas með að smella á þá með mús. -->
<!-- 1. Notaðu swipe til að stýra í hvaða átt Pacman á að fara, lengra swipe skilar meiri hraða. -->


<!-- [Að reikna fjarlægð á milli tveggja punkta](https://github.com/GunnarThorunnarson/Kennari-FORR3JS05DU/tree/master/Canvas#a%C3%B0-reikna-fjarl%C3%A6g%C3%B0-%C3%A1-milli-hnita-%C3%AD-canvas) -->

