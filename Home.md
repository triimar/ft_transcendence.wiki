# TODO

- Websocket demo
- List of functionalities to decide the message that web socket has to send
- Finalize website design v1 in Figma
- Create a pong game using canvas API in frontend
- Create the UI of the frontend

# Git commit format

```
noun(verb): message
```

A commit message should look like this:

```
Build(fix): Dockerfile typo

Frontend(style): wrong indentation
Frontend(refactor): move the game logic to its file game.js

Backend(feature): Websocket GameConsumer
Backend(chore): Websocket GameConsumer method send()
Backend(test): Websocket GameConsumer able to receive message correctly
```

If we realize we need more nouns, we can talk and add it here

Usable nouns:
- Frontend
- Backend
- Build

Usable verbs:
- fix
- refactor (used for renaming files, renaming variables across multiple files, changing code structure)
- feature (only used at the start of a feature)
- style (only used for styling, indentation, and variable name change in a single file)
- test (used when you wrote some tests for your feature/function)
- chore (used when all the above does not match the description)

# How to use GitHub project?

1. Make an issue in the Github project page, then you can see a number attached to the issue, e.g. #13
2. Create a branch locally using the number of the issue and push it to the repository:
```bash
git checkout -b td/13
git push -u origin td/13
```
3. On git push, you will see a link appearing on the terminal that allows you to make a merge request from the branch to the main branch. Click on it and create a merge request. On the right-hand side of the merge request page, you should link the merge request to the project on the `Projects` button, and the corresponding issue on the `development` button. Now your merge request will show in the Girhub Project page.
4. Any commits you push to this branch will be visible in the merge request. People can write comments on the merge request page if they desire. Once you are ready to merge the branch, click on `Reviewer` to request other people to review your merge request.

# Useful Commands

```bash
django-admin startproject myproject # to start Django project
```
```bash
pip freeze > requirements.txt #after installing anything, to update the requirements file
```

# Debugging

Please add here if you know how to debug in Python.

# Testing

Please add here if you know how to test in Python. I am pretty sure Python has some ways that allow you to write tests. It is important to include test code in the repository, so everyone knows what kind of case have you considered.

# Coding style
# Tools

- Packet analyzer for network troubleshooting that enables capturing network traffics: [Wireshark](https://www.wireshark.org/download.html)
- A Terminal application that allows you to do more complicated git stuffs: [Lazygit](https://github.com/jesseduffield/lazygit)
- Unix terminal for window users: [Clink](https://mridgers.github.io/clink/)
- A tool that allows you to find files on windows really fast: [Everything](https://www.voidtools.com)