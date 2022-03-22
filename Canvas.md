1. [Halló heimur með JavaScript í HTML](https://javascript.info/hello-world)
1. Canvas Tutorial (MDN)
   1. [Drawing shapes](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Drawing_shapes) _(sleppa `Path2D` og `SVG paths`)_
   1. [Applying styles and colors](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Applying_styles_and_colors)
   1. [Transformations](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Transformations)
   1. [Basic animation](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Basic_animations) _(sleppa kóðasýnidæmum)_
   1. [Advanced animations](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Advanced_animations) og [kóðasýnidæmi](https://github.com/GunnarThorunnarson/FORR3JS05DU/tree/master/Code/Leikjagerd) 
1. HTML5 Canvas Tutorial for Beginners (myndbönd)
   1. [Creating and resizing your Canvas](https://youtu.be/EO6OkltgudE?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL)
   1. [Drawing Elements](https://youtu.be/83L6B13ixQ0?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL)
   1. [Animation Elements](https://youtu.be/yq2au9EfeRQ?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL)
1. [Object building practice: Let's bounce some balls](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object_building_practice)
1. Ítarefni: [HTML5 Canvas and JavaScript Game Tutorial](https://www.youtube.com/watch?v=eI9idPTT0c4&list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL&index=16) _(myndband)_
 
---

### Sýnidæmi (uppsetning)

Í index.html

```HTML
<!DOCTYPE html>
<html>
<head>
    <meta charset='utf-8'>
    <title>Canvas sýnidæmi</title>
    <meta name='viewport' content='width=device-width, initial-scale=1'>  
</head>
<body>
    <!-- breyttu breidd og hæð -->
    <canvas id="tutorial" width="150" height="150"></canvas>
    <script src='app.js'></script>
</body>
</html>

```
Í app.js

```JavaScript
// canvas er breyta sem geymir vísun á <canvas> í html skrá.
var canvas = document.getElementById('tutorial');
var ctx = canvas.getContext('2d');

// rauður fylltur litur
ctx.fillStyle = 'rgb(200, 0, 0)';

// rétthyrningur með rauðum fylltum lit
ctx.fillRect(10, 10, 50, 50);

```

