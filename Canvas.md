#### Canvas API
Fylgdu tutorial og lærðu á grunnatriðin í [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial) 

- _sleppum; Path2D, SVG paths_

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
 