# cm-Dexter
hi this is cm Dexter im specializing in qa testing/java script/python
# Test Case: User Login (Manual)
**Priority:** High | **Category:** Functional/Security
### 2. The Automation Code (Playwright + JavaScript)
Create a file named `login.spec.js`. This is a professional script that uses modern 2026 standards like **auto-waiting** and **locators**.

```javascript
const { test, expect } = require('@playwright/test');

// Test Suite for E-commerce Login
test.describe('Login Functionality', () => {

  test.beforeEach(async ({ page }) => {
    // Go to the demo testing site
    await page.goto('www.saucedemo.com');
  });

  test('TC01: Successful Login with Valid Credentials', async ({ page }) => {
    await page.locator('[data-test="username"]').fill('standard_user');
    await page.locator('[data-test="password"]').fill('secret_sauce');
    await page.locator('[data-test="login-button"]').click();

    // Verify user reached the inventory page
    await expect(page).toHaveURL(/.*inventory.html/);
    await expect(page.locator('.title')).toHaveText('Products');
  });

  test('TC02: Failed Login with Wrong Password', async ({ page }) => {
    await page.locator('[data-test="username"]').fill('standard_user');
    await page.locator('[data-test="password"]').fill('wrong_password');
    await page.locator('[data-test="login-button"]').click();

    // Verify error message is visible
    const errorMsg = page.locator('[data-test="error"]');
    await expect(errorMsg).toBeVisible();
    await expect(errorMsg).toContainText('Username and password do not match');
  });
});  name: Playwright Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - name: Install dependencies
        run: npm install && npx playwright install --with-deps
      - name: Run Playwright tests
        run: npx playwright test
