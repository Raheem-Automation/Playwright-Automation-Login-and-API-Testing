# Playwright-Automation-Login-and-API-Testing# Playwright Automation – Login and API Testing
# Objective
Automate login functionality and validate API responses using Playwright with JavaScript.
# 1. UI Automation – Login Test
javascript
import { test, expect } from '@playwright/test';

test('Verify successful login', async ({ page }) => {

    await page.goto('https://example.com/login');

    await page.getByLabel('Email').fill('test@example.com');

    await page.getByLabel('Password').fill('Password123');

    await page.getByRole('button', { name: 'Login' }).click();

    await expect(page).toHaveURL(/dashboard/);

    await expect(
        page.getByText('Welcome')
    ).toBeVisible();

});

test('Verify invalid login', async ({ page }) => {

    await page.goto('https://example.com/login');

    await page.getByLabel('Email').fill('invalid@example.com');

    await page.getByLabel('Password').fill('WrongPassword');

    await page.getByRole('button', { name: 'Login' }).click();

    await expect(
        page.getByText('Invalid credentials')
    ).toBeVisible();

});
# 2. API Automation – GET Request
javascript
import { test, expect } from '@playwright/test';

test('Verify GET API response', async ({ request }) => {

    const response = await request.get(
        'https://jsonplaceholder.typicode.com/users/1'
    );

    expect(response.status()).toBe(200);

    const responseBody = await response.json();

    expect(responseBody.id).toBe(1);

    expect(responseBody.name).toBeTruthy();

    expect(responseBody.email).toBeTruthy();

    console.log(responseBody);

});
# 3. API Automation – POST Request
javascript
import { test, expect } from '@playwright/test';

test('Verify POST API request', async ({ request }) => {

    const response = await request.post(
        'https://jsonplaceholder.typicode.com/posts',
        {
            data: {
                title: 'QA Automation',
                body: 'Testing API using Playwright',
                userId: 1
            }
        }
    );

    expect(response.status()).toBe(201);

    const responseBody = await response.json();

    expect(responseBody.title).toBe('QA Automation');

    expect(responseBody.userId).toBe(1);

    console.log(responseBody);

});
# Concepts Covered

- Playwright UI Automation
- API Testing (GET and POST)
- Assertions using `expect()`
- Positive and Negative Testing
- Response Status Validation
- JSON Response Validation
- Reusable Automation Practices
# Execution
bash
npm init playwright@latest
npx playwright test
npx playwright show-report
*Note: The UI example uses illustrative selectors and an example URL. Replace them with your application's actual login page and selectors. The API examples use JSONPlaceholder's testing service.
