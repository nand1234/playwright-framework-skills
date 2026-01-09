# Playwright E2E Test Automation Framework

A comprehensive end-to-end test automation framework built with Playwright, featuring Page Object Model (POM), custom fixtures, API integration, and multi-environment configuration management.

## 🎯 Features

- ✅ **Page Object Model (POM)**: Maintainable and reusable page objects
- ✅ **Custom Fixtures**: Auto-injected page objects, API helpers, and utilities
- ✅ **Multi-Environment Support**: Dev, Staging, Production configurations
- ✅ **Multi-Tenant/Region Support**: Flexible tenant and region-based testing
- ✅ **API Integration**: Direct API testing and test data setup
- ✅ **Authentication Management**: Token-based auth handling
- ✅ **Route Mocking**: Intercept and mock API responses
- ✅ **Dynamic Configuration**: Environment-based URL and endpoint management
- ✅ **Test Data Management**: Centralized JSON-based test data
- ✅ **Comprehensive Reporting**: HTML and terminal reports with traces
- ✅ **Tag-Based Filtering**: Run specific test suites (@smoke, @regression)
- ✅ **Parallel Execution**: Configurable worker threads
- ✅ **Visual Debugging**: Screenshots and videos on failure

## 🤖 AI-Powered Framework Generation

This framework includes a comprehensive skill document ([playwright-framework-skill.md](skills/playwright-framework-skill.md)) that can be used with AI assistants like GitHub Copilot to automatically generate the framework structure.

### Using the Skill Document with AI

**Option 1: GitHub Copilot Chat (Recommended)**

1. Open the skill document: `skills/playwright-framework-skill.md`
2. Select all content (Ctrl+A / Cmd+A)
3. Open GitHub Copilot Chat
4. Paste the skill document content with a prompt like:
   ```
   Based on this Playwright framework skill document, generate the complete 
   framework structure with all files, including:
   - Playwright configuration
   - Page objects with base page
   - Custom fixtures
   - Configuration helpers
   - Test examples
   ```
5. The AI will generate all necessary files and structure for you

**Option 2: Other LLM Tools**

You can use the skill document with any LLM (Claude, ChatGPT, etc.):
- Copy the content of `skills/playwright-framework-skill.md`
- Paste it into your preferred AI tool
- Ask it to generate the framework based on the skill document
- The AI will create all files, configurations, and code structure

**Benefits:**
- ⚡ **Fast Setup**: Generate entire framework in minutes
- 🎯 **Accurate**: Based on proven patterns and best practices
- 🔧 **Customizable**: Easily adapt generated code to your needs
- 📚 **Learning Tool**: Understand framework architecture by seeing it generated

> **Note**: After AI generation, review the code and customize it for your specific application (URLs, selectors, API endpoints, etc.)

## 📋 Prerequisites

- **Node.js**: v16 or higher
- **npm**: v8 or higher (or yarn/pnpm)
- **Git**: For version control
- **VS Code** (recommended): For better development experience
- **GitHub Copilot** (optional): For AI-powered framework generation

## 🚀 Quick Start

### Option A: AI-Assisted Generation (Fastest)

1. Open `skills/playwright-framework-skill.md` in your IDE
2. Use GitHub Copilot Chat or any LLM to generate the framework
3. Follow the AI's instructions to create files and structure
4. Install dependencies and customize for your application

### Option B: Manual Setup

### Option B: Manual Setup

```bash
# Clone the repository (if applicable)
git clone <your-repo-url>
cd base-framework

# Install dependencies
npm install

# Install Playwright browsers
npx playwright install
```

### 2. Install Dependencies

```bash
# Core dependencies
npm install --save-dev @playwright/test
npm install --save-dev typescript @types/node

# Optional: Additional utilities
npm install moment      # For date handling in test data
```

## 🏗️ Building the Framework

You can build this framework in two ways:

### Method 1: AI-Assisted (Recommended for Speed)

Use the skill document with GitHub Copilot or any LLM to auto-generate the framework structure:

1. **Prepare**: Open your project folder in VS Code
2. **Access Skill**: Open `skills/playwright-framework-skill.md`
3. **Use AI**: 
   - GitHub Copilot Chat: Select the skill content and ask Copilot to generate the framework
   - Other LLMs: Copy the skill content and paste into ChatGPT/Claude with appropriate prompt
4. **Review & Customize**: Check generated files and adapt to your application
5. **Install & Test**: Run `npm install` and start testing

### Method 2: Manual Step-by-Step (For Learning)

Follow these steps to build the framework manually:

### Step 1: Initialize Project Structure

Create the following directory structure:

```bash
mkdir -p playwright/{pages,tests,utils/{fixtures,lib,settings}}
```

Your structure should look like:
```
playwright/
├── pages/                    # Page Object Models
│   ├── basePage.ts
│   ├── homePage.ts
│   ├── searchPage.ts
│   └── ...
├── tests/                    # Test specifications
│   ├── purchase.spec.ts
│   └── ...
├── utils/
│   ├── fixtures/
│   │   └── base.ts          # Custom fixtures
│   ├── lib/                 # Helper libraries
│   │   ├── configHelper.ts
│   │   ├── apiServiceA.ts
│   │   ├── dataGenerator.ts
│   │   └── authHelper.ts
│   └── settings/            # Configuration files
│       ├── environment-config.json
│       ├── test-data.json
│       └── api-endpoints.json
├── playwright.config.ts
└── package.json
```

### Step 2: Configure TypeScript

Create or update `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "outDir": "./dist",
    "rootDir": "./"
  },
  "include": ["playwright/**/*"],
  "exclude": ["node_modules"]
}
```

### Step 3: Create Playwright Configuration

Create `playwright.config.ts`:

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  timeout: 350_000,
  testDir: './playwright/tests',
  fullyParallel: false,
  retries: 2,
  workers: process.env.CI ? 2 : undefined,
  
  reporter: [
    ['html'],
    ['list', { printSteps: true, FORCE_COLOR: true }]
  ],
  
  use: {
    trace: 'on',
    video: 'off',
    screenshot: 'only-on-failure',
    navigationTimeout: 350000,
    actionTimeout: 98000,
    baseURL: process.env.BASE_URL || 'https://example.com'
  },
  
  expect: {
    timeout: 35000
  },
  
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] }
    },
    // Uncomment for cross-browser testing
    // {
    //   name: 'firefox',
    //   use: { ...devices['Desktop Firefox'] }
    // },
    // {
    //   name: 'webkit',
    //   use: { ...devices['Desktop Safari'] }
    // }
  ]
});
```

### Step 4: Create Configuration Files

**`playwright/utils/settings/environment-config.json`:**

```json
{
  "dev": {
    "baseUrl": {
      "tenant1": {
        "us": "https://dev-tenant1.example.com",
        "eu": "https://dev-tenant1.example.eu"
      }
    },
    "auth": {
      "adminToken": "dev-admin-token-123"
    }
  },
  "staging": {
    "baseUrl": {
      "tenant1": {
        "us": "https://staging-tenant1.example.com",
        "eu": "https://staging-tenant1.example.eu"
      }
    },
    "auth": {
      "adminToken": "staging-admin-token-456"
    }
  },
  "prod": {
    "baseUrl": {
      "tenant1": {
        "us": "https://tenant1.example.com",
        "eu": "https://tenant1.example.eu"
      }
    }
  }
}
```

**`playwright/utils/settings/test-data.json`:**

```json
{
  "tenant1": {
    "tenant1_US": {
      "products": {
        "featured": {
          "name": "Premium Widget",
          "id": "PROD-001",
          "price": 99.99
        }
      },
      "user": {
        "firstName": "Test",
        "lastName": "User",
        "address": "123 Main Street",
        "city": "New York",
        "state": "NY",
        "zipCode": "10001"
      }
    }
  }
}
```

### Step 5: Create Base Page

**`playwright/pages/basePage.ts`:**

```typescript
import { Page } from '@playwright/test';

export default class BasePage {
    page: Page;
    
    constructor(page: Page) {
        this.page = page;
    }

    async waitForResponse(url: string): Promise<any> {
        return await this.page.waitForResponse(
            response => response.url().includes(url)
        );
    }

    async mockApiResponse(
        regex: RegExp, 
        method: string, 
        responseBody: any, 
        status: number = 200
    ): Promise<void> {
        await this.page.route(regex, async (route) => {
            if (route.request().method() === method) {
                await route.fulfill({
                    status,
                    contentType: 'application/json',
                    body: JSON.stringify(responseBody)
                });
            } else {
                await route.continue();
            }
        });
    }
}
```

### Step 6: Create Configuration Helper

**`playwright/utils/lib/configHelper.ts`:**

```typescript
import testData from '../settings/test-data.json';
import environmentConfig from '../settings/environment-config.json';

class ConfigHelper {
    env: string;
    region: string;
    tenant: string;

    constructor(env: string, region: string, tenant: string) {
        this.env = env || 'dev';
        this.region = region || 'us';
        this.tenant = tenant || 'tenant1';
    }

    getTestData() {
        const key = `${this.tenant}_${this.region.toUpperCase()}`;
        return testData[this.tenant]?.[key];
    }

    getBaseUrl() {
        return environmentConfig[this.env]?.baseUrl?.[this.tenant]?.[this.region];
    }

    getAuthConfig() {
        return environmentConfig[this.env]?.auth;
    }
}

export default new ConfigHelper(
    process.env.ENV || 'dev',
    process.env.REGION || 'us',
    process.env.TENANT || 'tenant1'
);
```

### Step 7: Create Custom Fixtures

**`playwright/utils/fixtures/base.ts`:**

```typescript
import { test as base } from '@playwright/test';
import BasePage from '../../pages/basePage';
import configHelper from '../lib/configHelper';

// Define page classes
export const pageClasses = {
    basePage: BasePage,
    // Add more page objects here as you create them
};

export type PageFixtures = {
    [K in keyof typeof pageClasses]: InstanceType<typeof pageClasses[K]>;
};

type CustomFixtures = {
    configHelper: typeof configHelper;
    pages: PageFixtures;
};

export const test = base.extend<CustomFixtures>({
    configHelper: async ({}, use) => {
        await use(configHelper);
    },
    
    pages: async ({ page }, use) => {
        const instances = Object.fromEntries(
            Object.entries(pageClasses).map(([key, PageClass]) => 
                [key, new PageClass(page)]
            )
        ) as PageFixtures;
        await use(instances);
    }
});

export { expect } from '@playwright/test';
```

### Step 8: Create Your First Test

**`playwright/tests/example.spec.ts`:**

```typescript
import { test, expect } from '../utils/fixtures/base';

test.describe('Example Test Suite', () => {
    test('Navigate to home page @smoke', async ({ page, configHelper, pages }) => {
        // Get base URL from config
        const baseUrl = configHelper.getBaseUrl();
        
        // Navigate to the application
        await page.goto(baseUrl);
        
        // Wait for page to load
        await page.waitForLoadState('networkidle');
        
        // Assert page title or any element
        await expect(page).toHaveURL(baseUrl);
    });
});
```

### Step 9: Update package.json Scripts

Add test scripts to `package.json`:

```json
{
  "scripts": {
    "test": "npx playwright test",
    "test:dev": "ENV=dev REGION=us TENANT=tenant1 npx playwright test",
    "test:staging": "ENV=staging REGION=us TENANT=tenant1 npx playwright test",
    "test:prod": "ENV=prod REGION=us TENANT=tenant1 npx playwright test",
    "test:smoke": "ENV=staging REGION=us TENANT=tenant1 npx playwright test --grep @smoke",
    "test:regression": "ENV=staging REGION=us TENANT=tenant1 npx playwright test --grep @regression",
    "test:headed": "ENV=dev REGION=us TENANT=tenant1 npx playwright test --headed",
    "test:debug": "ENV=dev REGION=us TENANT=tenant1 npx playwright test --debug",
    "test:ui": "npx playwright test --ui",
    "report": "npx playwright show-report",
    "codegen": "npx playwright codegen"
  }
}
```

## 🧪 Running Tests

### Basic Test Execution

```bash
# Run all tests
npm test

# Run tests in specific environment
npm run test:dev
npm run test:staging
npm run test:prod
```

### Tag-Based Execution

```bash
# Run only smoke tests
npm run test:smoke

# Run regression tests
npm run test:regression

# Run tests with specific tag
ENV=dev REGION=us TENANT=tenant1 npx playwright test --grep @critical
```

### Advanced Options

```bash
# Run in headed mode (visible browser)
npm run test:headed

# Debug mode (step through tests)
npm run test:debug

# Run specific test file
npx playwright test playwright/tests/example.spec.ts

# Run tests in UI mode (interactive)
npm run test:ui

# Run with multiple workers (parallel)
npx playwright test --workers=4

# Run specific browser
npx playwright test --project=chromium
npx playwright test --project=firefox
```

### Environment Variables

You can pass environment variables to customize test execution:

```bash
# Custom environment configuration
ENV=staging REGION=eu TENANT=tenant2 npx playwright test

# With custom domain (for preview environments)
ENV=preview CUSTOM_DOMAIN=pr-123 REGION=us TENANT=tenant1 npx playwright test

# Multiple variables
ENV=prod REGION=us TENANT=tenant1 BASE_URL=https://custom.example.com npx playwright test
```

## 📊 Viewing Test Reports

### HTML Report

After test execution, view the HTML report:

```bash
npm run report
```

This will automatically open the HTML report in your browser with:
- Test results summary
- Failed test details
- Screenshots and traces
- Test execution timeline

### Terminal Output

By default, tests show step-by-step output in the terminal with color coding.

### Traces

For failed tests, Playwright automatically captures traces. View them in the HTML report or manually:

```bash
npx playwright show-trace playwright-report/trace.zip
```

## 🔍 Debugging Tests

### Method 1: Debug Mode

```bash
npm run test:debug
```

This opens Playwright Inspector where you can:
- Step through each action
- View page state
- Inspect locators
- Edit and re-run tests

### Method 2: VS Code Debugging

1. Install the "Playwright Test for VSCode" extension
2. Click on the green play button next to any test
3. Set breakpoints in your code
4. Use VS Code's debugging features

### Method 3: Console Logs

Add console logs in your tests:

```typescript
test('debug test', async ({ page }) => {
    console.log('Current URL:', page.url());
    console.log('Page title:', await page.title());
});
```

### Method 4: Pause Execution

```typescript
test('pause test', async ({ page }) => {
    await page.goto('https://example.com');
    await page.pause(); // Opens Playwright Inspector
});
```

## 🔧 Configuration Options

### Playwright Config Customization

Edit `playwright.config.ts` to modify:

- **Timeout**: Increase/decrease test timeout
- **Retries**: Number of retry attempts for failed tests
- **Workers**: Number of parallel workers
- **Browsers**: Add/remove browser projects
- **Base URL**: Default URL for navigation
- **Screenshots/Videos**: Capture settings

### Environment-Specific Settings

Modify configuration files in `playwright/utils/settings/`:

- **environment-config.json**: URLs, auth tokens per environment
- **test-data.json**: Test data per tenant/region
- **api-endpoints.json**: API endpoint URLs

## 📝 Writing New Tests

### 1. Create a New Page Object

```typescript
// playwright/pages/loginPage.ts
import { Page } from '@playwright/test';

export default class LoginPage {
    LOCATOR = {
        usernameInput: '[data-testid="username"]',
        passwordInput: '[data-testid="password"]',
        loginButton: '[data-testid="login-button"]'
    };
    
    page: Page;
    
    constructor(page: Page) {
        this.page = page;
    }

    async login(username: string, password: string) {
        await this.page.fill(this.LOCATOR.usernameInput, username);
        await this.page.fill(this.LOCATOR.passwordInput, password);
        await this.page.click(this.LOCATOR.loginButton);
    }
}
```

### 2. Register Page Object in Fixtures

Update `playwright/utils/fixtures/base.ts`:

```typescript
import LoginPage from '../../pages/loginPage';

export const pageClasses = {
    basePage: BasePage,
    loginPage: LoginPage, // Add new page
};
```

### 3. Write the Test

```typescript
// playwright/tests/login.spec.ts
import { test, expect } from '../utils/fixtures/base';

test('User can login @smoke', async ({ page, pages, configHelper }) => {
    const baseUrl = configHelper.getBaseUrl();
    
    await page.goto(`${baseUrl}/login`);
    await pages.loginPage.login('testuser@example.com', 'password123');
    
    await expect(page).toHaveURL(/\/dashboard/);
});
```

## 🎨 Best Practices

1. **Use Page Objects**: Keep test logic separate from page interactions
2. **Use Custom Fixtures**: Auto-inject dependencies instead of importing
3. **Use Tags**: Organize tests with @smoke, @regression, @critical tags
4. **Use Test Data**: Store test data in JSON files, not hardcoded
5. **Use Meaningful Names**: Test and method names should describe behavior
6. **Wait Strategies**: Use explicit waits, avoid arbitrary timeouts
7. **Stable Selectors**: Prefer data-testid over CSS classes
8. **API Setup**: Use API calls for test data setup, UI for verification
9. **Cleanup**: Clean up test data after test execution
10. **Modular Tests**: Keep tests independent and atomic

## 🐛 Troubleshooting

### Tests Timing Out

- Increase timeout in `playwright.config.ts`
- Check for slow network/API calls
- Use proper wait strategies

### Element Not Found

- Verify selector is correct
- Check if element is inside iframe
- Wait for element to be visible/attached
- Use `page.pause()` to inspect

### Flaky Tests

- Add explicit waits for dynamic content
- Check for race conditions
- Use `waitForLoadState('networkidle')`
- Increase `expect` timeout

### Browser Not Launching

```bash
# Reinstall browsers
npx playwright install --force

# Install system dependencies (Linux)
npx playwright install-deps
```

## 📚 Additional Resources

- [Playwright Documentation](https://playwright.dev)
- [Playwright API Reference](https://playwright.dev/docs/api/class-playwright)
- [Best Practices Guide](https://playwright.dev/docs/best-practices)
- [Selectors Guide](https://playwright.dev/docs/selectors)

## 🤝 Contributing

1. Follow the existing code structure and patterns
2. Add tests for new features
3. Update documentation as needed
4. Use meaningful commit messages
5. Review the skill document: [skills/playwright-framework-skill.md](skills/playwright-framework-skill.md)
6. Consider using AI tools to accelerate development while maintaining quality

## 📄 License

This project is licensed under the terms specified in your organization's policy.

---

**Happy Testing! 🚀**
