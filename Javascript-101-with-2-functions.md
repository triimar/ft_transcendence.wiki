Learning the syntax of a language is not hard, especially JavaScript. Here is a quick syntax tutorial on javascript: [learnxiny](https://learnxinyminutes.com/docs/javascript/). What is hard is the concept that is specific to the language. Writing javascript in the back-end (please don't) and in the front-end is very different, because in the backend your environment is a computer, it is just a normal program, in the front-end, your environment is the browser, it is a sandbox, an enclosed world. You are talking to the browser, which will talk to the actual computer when he feels like it.

## What does this sandbox offer?
1. A UI Tree - A tree structure that represents the UI. When you change something in the tree, the browser will redraw the UI accordingly. This is how you can get a node with an identifier. (of course, other functions allow you to get a node using other properties of the node, such as class, or CSS selector)

```html
<button id="hello-world-btn">Button</button>
```

```javascript
let button = getElementById("hello-world-btn");
```

Why is this important? With this single function, you can query any information on the screen, e.g. where it is positioned, who is its parent and children, what is its color, etc. Once you know you have the power to do so, next is just figuring out how to process this information, and do certain things, like playing sound, changing the UI tree, etc. For these specific topics, you can easily read the MDN documentation. Trust me, you can do more than you thought you could do with only this function. A hint, if you want to inspect the node, just copy the javascript line into your browser console, it will show you what kind of things you can do with the node.

2. User interaction - the most crucial part of a UI. You can attach functions to different nodes in the UI tree when you interact with that node, the attached functions on it will be executed.

Continuing with the previous example, you can use the `addEventListener` function to attach a function to a button, allowing it to change its text depending on whether it is clicked or not.

```html
<button id="hello-world-btn">Button</button>
```

```javascript
let button = getElementById("hello-world-btn");
let is_clicked = false;
button.addEventListener("click", function() {
    is_clicked = !is_clicked;
    if (is_clicked) {
        button.textContent = "Checked";
    }
    else {
        button.textContent = "Unchecked";
    }
});
```

You have learned the most important two concepts in Javascript-in-browser! 