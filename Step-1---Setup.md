# Setup

1) Install jest (https://www.npmjs.com/package/ts-jest). Steps:
a) `cd dinosour-profile`
b) `npm install -D jest jest-preset-angular @types/jest`
c) create file `src/setupJest.ts` and paste in the following contents

```
import 'jest-preset-angular';
import './jestGlobalMocks'; // browser mocks globally available for every test
```
d) create file `src/jestGlobalMocks.ts' and paste in the following contents

```
Object.defineProperty(window, 'CSS', {value: null});
Object.defineProperty(document, 'doctype', {
  value: '<!DOCTYPE html>'
});
Object.defineProperty(window, 'getComputedStyle', {
  value: () => {
    return {
      display: 'none',
      appearance: ['-webkit-appearance']
    };
  }
});
/**
 * ISSUE: https://github.com/angular/material2/issues/7101
 * Workaround for JSDOM missing transform property
 */
Object.defineProperty(document.body.style, 'transform', {
  value: () => {
    return {
      enumerable: true,
      configurable: true,
    };
  },
});
```
d) add this to package.json
```
{
  "jest": {
    "preset": "jest-preset-angular",
    "setupFilesAfterEnv": ["<rootDir>/src/setupJest.ts"],
    "testPathIgnorePatterns": ["<rootDir>/src/test.ts"] // this allow for karma not to conflict with Jest
  }
}
```