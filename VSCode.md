#### [JavaScript in Visual Studio Code](https://code.visualstudio.com/docs/languages/javascript)
- IntelliSense
- Snippets
- JSDoc support
- Hover Information
- Signature Help

--- 

#### Að keyra JavaScript skrá í VS Code
- Náðu í `code runner` extension og smelltu á play takkann í hægra efra horni í VS Code.
- Önnur leið er að nota terminal:
  1. Búðu til JavaScript skrá t.d.`app.js`
  1. Click View → terminal
  1. í terminal skaltu fara í möppuna sem inniheldur JavaScript skránna.
  1. Type: `node YourFileName.js`

Við þurfum að hafa [Node.js](https://nodejs.org/en/) í tölvunni, með honum fylgir [npm](https://www.npmjs.com/) (ein sog pip er fyrir python) sem er package manager.

---

#### Að keyra JavaScript í html skrá
1. Búðu til JavaScript skrá og gefðu henni heiti t.d. `app.js`
1. Búðu til html skrá t.d. `index.html` og vísaðu á JavaScript skrá með html taginu `<script>`

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
  <script src="app.js"></script>
</body>
</html>
```
---