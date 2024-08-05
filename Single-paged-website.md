## A trick in single paged website

A single-page website means that the interaction on the webpage does not refresh the entire page. When you click a button, it will send a request to the server, and the response (most of the time a JSON) would then be used in the frontend to change the UI tree, therefore you see something different on the screen.

In other words, the login page will have the URL of `https://example.com`, and the game page will have the same URL, and so as the tournament page. What if I want to share the tournament page with someone else, and when they log in, they see my tournament? But the URL is always the same.

The solution is to use the hash in the URL. Hash is a part of the URL that the server would ignore, and we can use it for our purpose.

- Home page: `https://exmaple.com`
- Game page: `https://exmaple.com#game`
- Tournament page: `https://example.com#tournament`

All 3 URLs would be seen as `https://exmaple.com` from the server's perspective. But in the front end, we can check the hash part of the URL to determine what the website should render. Check this single-paged website that I wrote to see what I mean: [dbg.biz](https://dbg.biz) This website has no server, yet it has multiple pages that you can navigate through by clicking the buttons. What is happening? The HTML of each page is included in the same HTML, but only one page is rendered depending on the hash of the URL. So when you click a button, it simply change the hash of the URL (change of hash would not trigger a GET request to the server), and renders the page.

```bash
curl https://dbg.biz # to download the source code of the website
```

## How to include HTML but not render it?

Use the template tag. Things inside the template would be rendered. But you can clone the contents to add them under an element, in this example, they will be added under the element `<div id="main"></div>`. This is the simplest setup:

```html
<button id="game-btn" type="button">Game</button>
<button id="tournament-btn" type="button">Tournament</button>
<div id="main"></div>
<template id="game-page">

</template>
<template id="tournament-page">

</template>
```

```javascript
function renderTemplate(container, template) {
    const clone = template.content.cloneNode(true);
    container.innerHTML = "";
    container.appendChild(clone);
}

window.addEventListener("hashchange", function() {
    let container = document.getElementById("main");
    switch (location.hash) {
        case "#game":
          renderTemplate(container, document.getElementById("game-page"));
          break;
        case "#tournament":
          renderTemplate(container, document.getElementById("tournament-page"));
          break;
      }
});

document.getElementById("game-btn").addEventListener("click", function() {
    window.location.hash = "#game";
});
document.getElementById("tournament-btn").addEventListener("click", function() {
    window.location.hash = "#tournament";
});

```