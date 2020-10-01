### Canvas API

- [MDN: Canvas Tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)


### Hermun (e. simulation)

1. [Part 1: Object building practice](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object_building_practice)
1. [Part 2: Object building practice (Adding features to our bouncing balls demo)](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Adding_bouncing_balls_features)
1. [Khan Academy: Natural Simulations](https://www.khanacademy.org/computing/computer-programming/programming-natural-simulations)

### Canvas uppsetning
Í index.html

```
<!DOCTYPE html>
<html>
<head>
    <meta charset='utf-8'>
    <title>Verkefni 2</title>
    <meta name='viewport' content='width=device-width, initial-scale=1'>
    <link rel='stylesheet' type='text/css' media='screen' href='main.css'>
</head>
<body>
    <canvas id="tutorial" width="150" height="150"></canvas>
    <script src='app.js'></script>
</body>
</html>

```
Í app.js

```
var canvas = document.getElementById('tutorial');
var ctx = canvas.getContext('2d');

```

<!--
* [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life)
* [Project: Electronic Life](https://eloquentjavascript.net/2nd_edition/07_elife.html)
-->
 