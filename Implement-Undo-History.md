# Algorithm
## Shape of State
```jsx
{
  past: Array<T>,
  present: T,
  future: Array<T>
}
```
## Handling Actions
### UNDO
* Remove *last* element from `past`
* Set `present` to *removed* element in previous step
* Insert old `present` at the *beginning* of `future`
### REDO
* Remove *first* element from `future`
* Set `present` to *removed* element in previous step
* Insert old `present` at the *end* of `past`
### Others
* Insert `present` at the *end* of `past`
* Set `present` to the *new* state after handling the action
* Clear the `future`

