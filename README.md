# Playwright E-commerce Testing

## Overview

A practice project demonstrating basic end-to-end 
test automation for an e-commerce web application 
using Playwright and TypeScript.

## Application Under Test

https://www.saucedemo.com/

## Tech Stack

- Playwright
- TypeScript
- Node.js

## Test Coverage

### Test 1 — User Authentication

- Successful login with valid credentials
- Verification of the inventory page URL
- Verification of the page title
- Shopping cart icon visibility
- Product list availability

### Test 2 — Shopping Cart

- Adding a product to the cart
- Shopping cart counter verification
- Product name verification in the cart
- Removing a product from the cart
- Empty cart validation

## Browser Coverage

- Chromium
- Firefox
- WebKit

## Installation

```bash
npm install
npx playwright install
```

## Running Tests

```bash
npx playwright test
```

## Test Report

```bash
npx playwright show-report
```

## Author

Iryna Smilyk — Manual QA Engineer
