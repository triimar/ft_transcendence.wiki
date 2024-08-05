# Website design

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

# Debugging

Please add here if you know how to debug in Python.

# Testing

Please add here if you know how to test in Python. I am pretty sure Python has some ways that allow you to write tests. It is important to include test code in the repository, so everyone knows what kind of case have you considered.

# Coding style