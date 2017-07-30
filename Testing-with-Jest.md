## Jest
Jasmine-based Test framework
Automatically mocking all modules -> Specify what NOT to mock

# Mock

- Return pre-determined values.
- Verify how many times function has been called; with what arguments.
- Track objects instantiated from a mock with the 'new' keyword.

#### Disable mocking
- Disable mocking for a Single Module
```javascript
jest.dontMock("myModule")
```
- Libraries (ie: jQuery, Underscore) are usually not mocked: specify in `package.json`
- Toggling automatic mocking: `jest.autoMockOff()` - `jest autoMockOn()`

### Manual mocks
`__mocks__` folder: Manual mocks



# Test (Jasmine based)
- `beforeEach` - `afterEach` - `beforeAll` - `afterAll`
- `describe`: group of test
- `it`: define a single test
- Assertion: `expect` - `assert`

# Configuration
jest section in `package.json`

```json
"jest": {
    "scriptPreprocessor": "<rootDir>/node_modules/babel-jest",
    "testFileExtensions": [
      "es6",
      "js"
    ],
    "moduleFileExtensions": [
      "js",
      "json",
      "es6"
    ],
    "unmockedModulePathPatterns": [
      "react"
    ],
    "collectCoverage": true
  }
```
