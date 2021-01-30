#### Canvas API
- [Canvas tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial) 
  1. Basic usage, _sjá sýnidæmi hér að neðan_
  2. Drawing shapes, _sleppa; Path2D, SVG paths_
  3. Applying styles and colors
  4. Drawing text
  5. Using images
  6. Transformations
  7. Compositing and clipping
  8. **Geyma fyrir leikjagerð**: Basic animations _(skoða sýnidæmi lauslega)_
  9. **Geyma fyrir leikjagerð**: Advanced animations _(skoða sýnidæmi mjög vel)_
- [HTML5 Canvas Tutorial for Beginners (myndbönd)](https://www.youtube.com/playlist?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL)

---

#### Sýnidæmi

Í index.html

```HTML
<!DOCTYPE html>
<html>
<head>
    <meta charset='utf-8'>
    <title>Verkefni 3.1</title>
    <meta name='viewport' content='width=device-width, initial-scale=1'>
    <link rel='stylesheet' type='text/css' media='screen' href='main.css'>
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
 