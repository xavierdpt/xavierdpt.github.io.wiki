# https://www.youtube.com/@KevinPowell/videos

## [How to create an awesome navigation bar with HTML & CSS](https://www.youtube.com/watch?v=FEmysQARWFU)
19:02 12 oct 2016

```html/body/header/div[class="container"]/nav/ul/li/a```

Base CSS
```
.container { width: 80%; margin: 0 auto; }
nav { float: right; }
nav ul { margin: 0; padding:0; list-style: none; }
nav li { display: inline-block; margin-left: 20px; padding-top: 25px; }
nav a { text-decoration: none; text-transform: uppercase; }
nav a:hover { /* ... */ }
```

Effect CSS
```
nav li { position: relative; }
nav a::before { content:''; display: block; height: 5px; width: 100%; background-color: #444; position:absolute; }
```

If a container has two elements, one is float left, the other is float right, then the container's height becomes 0px.

One solution: use ``::after { content:''; display: table; clear: both; }`` on the container's parent.