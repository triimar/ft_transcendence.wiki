Updated design (15 Sept 2024):

<img width="1512" alt="main_page" src="https://github.com/user-attachments/assets/116cce94-a078-42c1-9645-8fe483d7deef">
<img width="1512" alt="room_page" src="https://github.com/user-attachments/assets/9c6d9bfc-4a7a-4b7f-addc-b158bea0f273">

This page is meant to give you insight into UI design 

## Step 1: Brainstorm some concept

When you design a good website, it is important to have a concept or a form, and every visual decision revolves around that one thing.

- For example, you can make your website look like a book, but normally it has a high requirement for the images presented on the website because everything would be a play of fonts and images.
- For example, you can use "a ball" as the form. You can make all the buttons have no borders, but for things you want the user to pay attention to, those buttons would have a circular border. And they would resemble the ball in the pong game. In that way, users would feel that the game is an integrated part of the website.
- For example, you can make your website look like pixel art. The user's avatars are generated pixel avatars. The aviator is holding the bar to hit the ball, which is a square (because it is pixelated).
- For example, if you realized you want to integrate the website with CLI, then why not make the website look like a terminal? Each frame of the game is just a string of ASCII characters. When the user goes to the website, they see a terminal, and it tells them what they can do, for example, login would look like SSH login.

Being a programmer is beneficial at this stage because you can imagine how easy/hard to implement it. These are some factors that can increase/decrease development time:

1. How many things can be static content (UI that does not need a server to send things to you) in the design? The less it needs to talk to the server to render something, the better. Even if it requires the server to send things to you, can you minimize the amount of times you need to request data?
2. How many visually different elements are there in the design? Remember for each different thing, you need to specifically code it. And the more different things exist in the design, the more likely the user will get overwhelmed and lose track of the thing (in our case, the game) we want the player to pay attention to.
3. Design should not depend on animation. Animation is good, but it's like the cherry on the cake, it only works if the UI can stand by itself. Also, design that relies on animation is a pain in the ass to code with, because the logic relies on the animation. We know that the game would have a lot of animation, but it's unavoidable. However, the rest of the UI design should not rely on animation.

## Step 2: List out important information that needs to be presented on each page

1. Login page
    - username
    - password
    - login with intra
    - register

2. Profile page
    - profile picture
    - user name
    - game history
    - user password (only in my own profile)
    - change the password (only in my own profile)
    - intra-account link (only in my own profile)

3. Main page
    - show all 1v1 rooms
    - show all tournament rooms (any rooms that have more than 2 people are automatically tournament rooms)
    - add room

4. Room page
    - Display all present players
    - Invite users
    - game customization settings (only room creator can set those settings)
    - set the maximum number of players
    - available power-ups
    - if the number of players is odd, either allow AI to be one of the players or let that player able to view other player’s game
    - invite-only

5. Game page
    - Display both players
    - score
    - game canvas
    - game settings tag (show the format of the game, any customized game setting will be displayed here. Only display, it is not configurable here. It should have been properly configured in the room page)
    - Give up button
    - tournament matching tree (only in tournament rooms)

6. In all pages:
    - Website logo (clicking on it returns the player to the main page. If someone is on the game page, he will be asked if he is sure to leave the game
    - button to make all UI be different languages
    - Player profile button
    - footer, including information about us

## Step 3: Draft mockups of the webpage

Please see the mockups by clicking here: [Website design in Figma](https://www.figma.com/design/TmVu08yErXJYjm6s4eOevh/Transendence?node-id=0-1&t=X2pfiTxZDdxiw4Vo-1). Usually multiple versions of multiple ideas would be drawn out in these mockups. This allows one to feel that that is the thing we want to strive for.

## Step 4: Details

After different attempts in the last step, the following must be decided:

1. Fonts, including the font size we would use
2. Color scheme
3. A defined visual language. Similar elements should appear in the same UI, and they create consistency for the UI so players can learn the UI once and can **INTUITIVELY** use it in the future. For example, in the "cute-things" design, filled boxes represent players and things that players can interact with within the game. Normal UI is always a white box with 3px black borders. Buttons themselves also have 3px black borders, and sometimes it might seem to have thicker borders because it is in a container (which has 3px black borders as well). These seemingly thicker borders should tell users where to click for things that are outside of the game, like customizations, and settings.

In a professional setting, these details, together with the finalized mockup, will be delivered to the client in a single document, like this: [example](https://www.playbook.com/s/tsang-hei-yiu/a1cyt1MjHQWcCZxfBBsu2tna?assetToken=YHNKww4LBa7yKxLmXbPVN3fJ)