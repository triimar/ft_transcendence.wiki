> Work in progress

There is always an interplay between the data and the UI. Data inform how the UI should be rendered. When the user interacts with the UI, the corresponding data will change accordingly. There are two ways to handle this interplay:

1. Modal View Controller model. What this design does is centralize all the data, named "modal". So all the data would be stored in a convenient data structure that can be queried such as a Map. A controller would grab data from Modal and tell a View how to render stuff. Well, as you might have guessed, View is the guy who draws stuff. When the user interacts with the UI, the View will tell the controller something has changed, and the controller will go to Modal and tell him to update the data according to the user's interaction.

This is very structured, but there is always a lag between the Modal (data) and View (UI) because there is always a middleman. Data and UI live very far away. The coding experience can be quite terrible, you make a change, you have to change how data is stored, and then you also have to change how to render it differently, and how the middleman should react. So it comes to the second option.

2. Get rid of the middleman and attach the data directly to different parts of the UI tree. The UI node owns the data, so on interaction, it knows where to change the data. It makes it easy to make interactive UI. In the Web world, the "web component" can help to leverage this design because it allows you to create your HTML element where you can add your data and methods to the element. But what if I need to store data that is not visible so you cannot attach it to any UI? Or do you need to store the data in a way that is easy to be queried? Well, you will have to store them separately and end up doing something like Modal View Controller. Then what is the point? Well, the point is you try to minimize the amount of data needed to live far away from the UI element that represents them. 

--------------------------

- Web components encapsulate methods that can run on that UI element and the CSS styling that applies only to that element. 
[Styling inside Shadow DOM](https://jordanbrennan.hashnode.dev/8-ways-to-style-the-shadow-dom)
- Utilize CSS variables to control overall UI settings, such as colors, size, etc.
- Use em, rem, vh, vw, % to make the webpage responsive
- Use URI hash to switch between pages

- fetch call can be encapsulated inside web components. Web components also allow you to define how components can interact. Think of it as attaching functions to UI elements.
- Some global objects that would trigger methods on the web components. E.g. A Web socket receiver that sends and receives information from the server. On receive, interact with web components.