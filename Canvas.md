- [HTML5 Canvas Tutorial for Beginners (myndbönd)](https://www.youtube.com/playlist?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL)
- [Canvas tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial) 
  1. Basic usage, 
     - sjá sýnidæmi hér að neðan
  1. Drawing shapes, 
     - sleppa `Path2D` og `SVG paths`
  1. Applying styles and colors
  1. Drawing text
  1. Using images
  1. Transformations
  1. Compositing and clipping
  1. **Geyma fyrir leikjagerð**: Basic animations _(skoða sýnidæmi lauslega)_
  1. **Geyma fyrir leikjagerð**: Advanced animations _(skoða sýnidæmi mjög vel)_

---

#### Sýnidæmi (uppsetning)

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
<!--

---
- Fun with HTML5 Canvas (JS30)
- Whack A Mole Game

-->