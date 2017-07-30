## Jest
Jasmine-based Test framework
Automatically mocking all modules -> Specify what NOT to mock

# Mock

#### Disable mocking
- Disable mocking for a Single Module
```javascript
jest.dontMock("myModule")
```
- Libraries (ie: jQuery, Underscore) are usually not mocked: specify in `package.json`
- Toggling automatic mocking: `jest.autoMockOff()` - `jest autoMockOn()`

### Manual mocks
`__mocks__` folder: Manual mocks
