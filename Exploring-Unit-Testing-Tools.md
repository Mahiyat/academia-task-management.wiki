# Exploring Unit Testing Tools (Mocha, Jest, and Cypress)

## Authors
Mahiyat Tanzim(MT), S.I.M Adnan(SIA), Snigdha Rahman(SR)

## Pre-setup:

1. Use Yarn for package installations.
2. Integrate ESLint coding standard.
3. Add the following lines to `package.json` after version for using import/export (except for working with Jest):

   ```json
   "version": "1.0.0",
   "type": "module",
   "sourceType": "module"
   ```

## Contents in `index.js` file:

```javascript
function add(num1, num2) {
  return num1 + num2;
}

function subtract(num1, num2) {
  return num1 - num2;
}

function multiply(num1, num2) {
  return num1 * num2;
}

function divide(num1, num2) {
  return num1 / num2;
}

export { add, subtract, multiply, divide };
```

## Test Suite:

| Function   | Input    | Expected Output |
|------------|----------|-----------------|
| add        | 2, 3     | 5               |
| add        | -2, -3   | -5              |
| add        | -2, 3    | 1               |
| subtract   | 5, 2     | 3               |
| subtract   | -5, -2   | -3              |
| subtract   | 5, -2    | 7               |
| multiply   | 3, 4     | 12              |
| multiply   | -3, -4   | 12              |
| multiply   | -3, 4    | -12             |
| divide     | 10, 2    | 5               |
| divide     | -10, -2  | 5               |
| divide     | -10, 2   | -5              |
| divide     | 10, 0    | Infinity        |
| divide     | 0, 0     | NaN             |

## Mocha:

### Step 1: Install Mocha and Chai

Install Mocha as the testing framework and Chai as the assertion library:

```bash
yarn add mocha chai --dev
```

### Step 2: Create a Test Folder

Create a `test` folder in the project root to write test cases.

### Step 3: Write Test Cases

Create a file named `index.test.js` inside the `test` folder:

```javascript
import { expect } from "chai";
import { add, subtract, multiply, divide } from "../index.js";

describe("Math Functions", () => {
  it("should add two positive numbers", () => {
    const result = add(2, 3);
    expect(result).to.equal(5);
  });

  it("should add two negative numbers", () => {
    const result = add(-2, -3);
    expect(result).to.equal(-5);
  });

  it("should add one positive and one negative number", () => {
    const result = add(-2, 3);
    expect(result).to.equal(1);
  });

  it("should subtract two positive numbers", () => {
    const result = subtract(5, 2);
    expect(result).to.equal(3);
  });

  it("should subtract two negative numbers", () => {
    const result = subtract(-5, -2);
    expect(result).to.equal(-3);
  });

  it("should subtract one positive and one negative number", () => {
    const result = subtract(5, -2);
    expect(result).to.equal(7);
  });

  it("should multiply two positive numbers", () => {
    const result = multiply(3, 4);
    expect(result).to.equal(12);
  });

  it("should multiply two negative numbers", () => {
    const result = multiply(-3, -4);
    expect(result).to.equal(12);
  });

  it("should multiply one positive and one negative number", () => {
    const result = multiply(-3, 4);
    expect(result).to.equal(-12);
  });

  it("should divide two positive numbers", () => {
    const result = divide(10, 2);
    expect(result).to.equal(5);
  });

  it("should divide two negative numbers", () => {
    const result = divide(-10, -2);
    expect(result).to.equal(5);
  });

  it("should divide one positive and one negative number", () => {
    const result = divide(-10, 2);
    expect(result).to.equal(-5);
  });

  it("should return Infinity when a non-zero number is divided by zero", () => {
    const result = divide(10, 0);
    expect(result).to.equal(Infinity);
  });

  it("should return NaN when zero is divided by zero", () => {
    const result = divide(0, 0);
    expect(result).to.be.NaN;
  });
});
```

### Step 4: Add a Test Script in `package.json`

```json
"scripts": {
  "lint": "eslint .",
  "test": "mocha"
}
```

### Step 5: Run Tests

Run tests using Yarn:

```bash
yarn test
```

### Expected Output:
If all tests pass, you should see output like this:<br>
![Mocha Test Output](resources/images/mocha_test_ouput.png)

## Jest:

### Step 1: Install Jest

Install Jest as a development dependency:

```bash
yarn add jest --dev
```

### Step 2: Modify `package.json`

Add a test script for Jest:

```json
"scripts": {
  "lint": "eslint .",
  "test": "jest"
}
```

### Step 3: Create a `__tests__` Folder

Create a `__tests__` folder for test files.

### Step 4: Write Test Cases

Create `index.test.js` in the `__tests__` folder:

```javascript
const { add, subtract, multiply, divide } = require('../index');

test('add two positive numbers', () => {
  expect(add(2, 3)).toBe(5);
});

test('add two negative numbers', () => {
  expect(add(-2, -3)).toBe(-5);
});

test('add one positive and one negative number', () => {
  expect(add(-2, 3)).toBe(1);
});

test('subtract two positive numbers', () => {
  expect(subtract(5, 2)).toBe(3);
});

test('subtract two negative numbers', () => {
  expect(subtract(-5, -2)).toBe(-3);
});

test('subtract one positive and one negative number', () => {
  expect(subtract(5, -2)).toBe(7);
});

test('multiply two positive numbers', () => {
  expect(multiply(3, 4)).toBe(12);
});

test('multiply two negative numbers', () => {
  expect(multiply(-3, -4)).toBe(12);
});

test('multiply one positive and one negative number', () => {
  expect(multiply(-3, 4)).toBe(-12);
});

test('divide two positive numbers', () => {
  expect(divide(10, 2)).toBe(5);
});

test('divide two negative numbers', () => {
  expect(divide(-10, -2)).toBe(5);
});

test('divide one positive and one negative number', () => {
  expect(divide(-10, 2)).toBe(-5);
});

test('return infinity when a non-zero number is divided by zero', () => {
  expect(divide(10, 0)).toBe(Infinity);
});

test('return NaN when zero is divided by zero', () => {
  expect(divide(0, 0)).toBeNaN();
});
```

### Step 5: Run the Tests

Run the tests:

```bash
yarn test
```

### Expected Output:
![Jest Test Output](resources/images/jest_test_output.png)

## Cypress:

### Step 1: Install Cypress

Install Cypress as a development dependency:

```bash
yarn add cypress --dev
```

### Step 2: Add Additional Dependencies (Linux)

For Linux, install dependencies:

```bash
apt-get install libgtk2.0-0 libgtk-3-0 libgbm-dev libnotify-dev libnss3 libxss1 libasound2 libxtst6 xauth xvfb
```

### Step 3: Set Up Cypress

Initialize Cypress:

```bash
yarn run cypress open
```

### Step 4: Create a Test for `index.js`

Add a new file in `cypress/e2e` (e.g., `index.cy.js`).

### Step 5: Write Test Cases

Write tests for the functions:

```javascript
import { add, subtract, multiply, divide } from '../../index';

describe('Math Functions', () => {
  it('should add two positive numbers', () => {
    const result = add(2, 3);
    cy.wrap(result).should('equal', 5);
  });

  it('should add two negative numbers', () => {
    const result = add(-2, -3);
    cy.wrap(result).should('equal', -5);
  });

  it('should add one positive and one negative number', () => {
    const result = add(-2, 3);
    cy.wrap(result).should('equal', 1);
  });

  it('should subtract two positive numbers', () => {
    const result = subtract(5, 2);
    cy.wrap(result).should('equal', 3);
  });

  it('should subtract two negative numbers', () => {
    const result = subtract(-5, -2);
    cy.wrap(result).should('equal', -3);
  });

  it('should subtract one positive and one negative number', () => {
    const result = subtract(5, -2);
    cy.wrap(result).should('equal', 7);
  });

  it('should multiply two positive numbers', () => {
    const result = multiply(3, 4);
    cy.wrap(result).should('equal', 12);
  });

  it('should multiply two negative numbers', () => {
    const result = multiply(-3, -4);
    cy.wrap(result).should('equal', 12);
  });

  it('should multiply one positive and one negative number', () => {
    const result = multiply(-3, 4);
    cy.wrap(result).should('equal', -12);
  });

  it('should divide two positive numbers', () => {
    const result = divide(10, 2);
    cy.wrap(result).should('equal', 5);
  });

  it('should divide two negative numbers', () => {
    const result = divide(-10, -2);
    cy.wrap(result).should('equal', 5);
  });

  it('should divide one positive and one negative number', () => {
    const result = divide(-10, 2);
    cy.wrap(result).should('equal', -5);
  });

  it('should return Infinity when a non-zero number is divided by zero', () => {
    const result = divide(10, 0);
    cy.wrap(result).should('equal', Infinity);
  });

  it('should return NaN when a zero is divided by zero', () => {
    const result = divide(0, 0);
    cy.wrap(result).should('be.NaN');
  });
});
```

### Step 6: Modify `package.json`

Add a script for Cypress:

```json
"scripts": {
  "lint": "eslint .",
  "test": "cypress open"
}
```

### Step 7: Run Cypress

Run Cypress tests:

```bash
yarn test
```

### Step 8: Running Tests in Headless Mode (Optional)

Run in headless mode:

```bash
yarn run cypress run
```

### Expected Output:
User Interface:
![Cypress UI Test Output](resources/images/cypress_test_output_ui.png)

Terminal:<br>
![Cypress Terminal Test Output Part 1](resources/images/cypress_test_output_terminal1.png)
![Cypress Terminal Test Output Part 2](resources/images/cypress_test_output_terminal2.png)

## Observations:

1. **Jest's limited support for ES6**: May require additional configurations like Babel.
2. **Cypress setup challenges**: Extra setup is needed on Linux, and Dockerization is recommended for Windows.
3. **Mocha-Chai's simplicity and flexibility**: No issues with ES6 syntax, making it suitable for various environments.
4. **Broad compatibility**: Works with different JavaScript versions without additional setup.

### Conclusion

Mocha is chosen for its simplicity, flexibility, and ease of integration.
