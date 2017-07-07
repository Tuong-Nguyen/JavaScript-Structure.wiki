# Purpose
* Test ajax call
* Assert executed actions
# Need
Mock 2 things:
* Store: using `redux-mock-store`
* HTTP calls: using `nock` (we add wiki for mock api so there is no `nock`)
# Steps
## Import
* `thunk`
* Redux mock store
```jsx
import thunk from 'redux-thunk';
import configureMockStore from 'redux-mock-store';
```
## Configure mock store with `thunk` middleware
```jsx
const middleware = [thunk];
const mockStore = configureMockStore(middleware);
```
## Define the test case with `callback`
```jsx
it('should create BEGIN_AJAX_CALL and LOAD_COURSES_SUCCESS when loading courses', (done) => {});
```
## Create mock store with expected actions
```jsx
    const expectedActions = [
      {type: types.BEGIN_AJAX_CALL},
      {type: types.LOAD_COURSES_SUCCESS, body: {course:[{id: 1, firstName:'Cory', lastName:'House'}]}}
    ];

    const store = mockStore({courses:[]}, expectedActions);
```
## Dispatch the actions and assert the promise callback
```jsx
    store.dispatch(courseActions.loadCourses()).then(()=>{
      const actions = store.getActions();
      expect(actions[0].type).toEqual(types.BEGIN_AJAX_CALL);
      expect(actions[1].type).toEqual(types.LOAD_COURSES_SUCCESS);
    });
```
## Tell Mocha the async work is completed
```jsx
done();
```