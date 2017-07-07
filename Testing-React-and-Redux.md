# Planning
## What
* Presentation component
### Rendering Options
| Shallow Render              | Render into Document       |
|-----------------------------|----------------------------|
| Fast                        |           Slower           |
| Test in isolation           |   Test set of components   |
| No refs or interactions yet | Test refs and interactions |
| Recommended for the future  |                            |
## How
Mocha + Expect
```
npm install mocha expect --save-dev
```
## Where
In-memory DOM via JSDOM
```
npm install jsdom --save-dev
```
## Helper
Enzyme
```
npm install enzyme --save-dev
```
# React Testing
# Redux Testing
## What?
* [Container component](Container-Component-Testing)
   * Markup
   * Behavior
* Redux
   * Action Creator
   * Thunks
   * Reducers
   * Store