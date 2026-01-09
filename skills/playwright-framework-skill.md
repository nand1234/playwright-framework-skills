# Playwright E2E Test Framework Skill

## Overview
This skill helps build a comprehensive Playwright E2E testing framework with Page Object Model (POM), custom fixtures, API integration, and environment-based configuration management. This framework can be applied to any web application requiring end-to-end testing.

## Framework Architecture

### 1. Project Structure
```
playwright/
├── pages/                    # Page Object Models (POM)
│   ├── basePage.ts          # Base page with common utilities
│   ├── homePage.ts          # Home/landing page interactions
│   ├── searchPage.ts        # Search/listing page interactions
│   ├── productPage.ts       # Product/item detail page
│   ├── cartPage.ts          # Shopping cart page
│   ├── checkoutPage.ts      # Checkout flow
│   ├── paymentPage.ts       # Payment handling
│   ├── confirmationPage.ts  # Order confirmation
│   └── ...                  # Other page objects
├── tests/                   # Test specifications
│   ├── purchase.spec.ts     # Purchase flow tests
│   ├── search.spec.ts       # Search functionality tests
│   └── ...                  # Other test suites
├── utils/
│   ├── fixtures/
│   │   └── base.ts         # Custom test fixtures
│   ├── lib/                # Helper libraries
│   │   ├── configHelper.ts # Environment/tenant configuration
│   │   ├── apiServiceA.ts  # Service A API wrapper
│   │   ├── apiServiceB.ts  # Service B API wrapper
│   │   ├── dataGenerator.ts # Test data generation
│   │   └── authHelper.ts   # Authentication/token management
│   └── settings/           # Configuration JSON files
│       ├── environment-config.json
│       ├── test-data.json
│       └── api-endpoints.json
├── playwright.config.ts    # Playwright configuration
└── package.json           # Dependencies and scripts
```

### 2. Core Configuration

#### Playwright Config Pattern
```typescript
export default defineConfig({
  timeout: 350_000,
  testDir: './tests',
  fullyParallel: false,
  retries: 2,
  workers: process.env.CI ? 2 : undefined,
  reporter: [['html'], ['list', { printSteps: true, FORCE_COLOR: true }]],
  use: {
    trace: 'on',
    video: 'off',
    screenshot: 'only-on-failure',
    navigationTimeout: 350000,
    actionTimeout: 98000
  },
  expect: {
    timeout: 35000
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } }
  ]
});
```

#### Environment Variables Management
Use environment variables passed via npm scripts:
```json
{
  "scripts": {
    "test:dev": "ENV=dev REGION=us TENANT=tenant1 npx playwright test",
    "test:staging": "ENV=staging REGION=eu TENANT=tenant1 npx playwright test",
    "test:prod": "ENV=prod REGION=us TENANT=tenant1 npx playwright test --grep @smoke"
  }
}
```

### 3. Custom Fixtures Pattern

#### Base Fixture Structure
Create `utils/fixtures/base.ts` with:
- **Class Fixtures**: Singleton utility classes (configHelper, apiServiceA, etc.)
- **Page Fixtures**: Page object instances
- **Helper Fixtures**: Test setup functions (setupAuthenticatedUser, createTestOrder, etc.)

```typescript
type classFixtures = {
    configHelper: typeof configHelper;
    apiServiceA: typeof apiServiceA;
    apiServiceB: typeof apiServiceB;
    dataGenerator: typeof dataGenerator;
    // ... other API wrappers
};

export const pageClasses = {
    basePage: BasePage,
    homePage: HomePage,
    searchPage: SearchPage,
    productPage: ProductPage,
    cartPage: CartPage,
    checkoutPage: CheckoutPage,
    // ... all page objects
};

export type PageFixtures = {
    [K in keyof typeof pageClasses]: InstanceType<typeof pageClasses[K]>;
};

type helperFixtures = {
    setupAuthenticatedUser: (params: {...}) => Promise<{ page: Page }>;
    createTestOrder: (params: {...}) => Promise<{ orderId: string }>;
    // ... other helper functions
};

export const test = base.extend<TestFixtures>({
    configHelper: async ({}, use) => { await use(configHelper); },
    
    pages: async ({ page }, use) => {
        const instances = Object.fromEntries(
            Object.entries(pageClasses).map(([key, PageClass]) => 
                [key, new PageClass(page)]
            )
        ) as PageFixtures;
        await use(instances);
    },
    
    setupAuthenticatedUser: async ({ request, page }, use) => {
        await use((params) => setupAuthenticatedUser(request, { ...params, page }));
    },
    
    startExchangeWithShire: async ({ request, page }, use) => {
        await use((params) => startExchangeWithShire(request, { ...params, page }));
    }
});
```

### 4. Base Page Pattern

#### BasePage with Reusable Utilities
```typescript
import { Page } from '@playwright/test';

export default class BasePage {
    page: Page
    constructor(page: Page) {
        this.page = page;
    }

    // Wait for specific API response
    async waitForResponse(url: string): Promise<any> {
        return await this.page.waitForResponse(
            response => response.url().includes(url)
        );
    }

    // Wait for specific API request
    async waitForRequest(url: string): Promise<any> {
        return await this.page.waitForRequest(
            request => request.url().includes(url)
        );
    }

    // Mock API response with regex pattern
    async mockApiResponse(
        regex: RegExp, 
        method: string, 
        responseBody: any, 
        status: number
    ): Promise<void> {
        await this.page.route(regex, async (route) => {
            if (route.request().method() === method) {
                await route.fulfill({
                    status: status,
                    contentType: 'application/json',
                    body: JSON.stringify(responseBody)
                });
            } else {
                await route.continue();
            }
        });
    }

    // Handle common popup/notification elements
    async handleNotification() {
        // Implement based on your application's notification patterns
        // Example: await this.page.addLocatorHandler(
        //     this.page.locator('[data-testid="notification-close"]'), 
        //     async () => {
        //         await this.page.locator('[data-testid="notification-close"]').click();
        //     }
        // );
    }
}
```

### Example: Search Page Pattern
```typescript
import { Page } from '@playwright/test';

export default class SearchPage {
    LOCATOR = {
        // Define locators based on your application's actual selectors
        // Example patterns:
        // searchInput: '[data-testid="search-input"]',
        // searchButton: '[data-testid="search-button"]',
        // sortBySelect: '[data-testid="sort-select"]',
    }
    
    page: Page
    constructor(page: Page) {
        this.page = page;
    }

    async search(query: string) {
        // Implement based on your application's search functionality
        await this.page.fill(this.LOCATOR.searchInput, query);
        await this.page.click(this.LOCATOR.searchButton);
        await this.waitForResults();
    }

    async sortBy(option: string) {
        // Implement based on your application's sorting functionality
        await this.page.selectOption(this.LOCATOR.sortBySelect, option);
        await this.waitForResults();
    }

    async waitForResults() {
        // Implement appropriate wait strategy for your application
        await this.page.waitForLoadState('networkidle');
    }
}
```

### 5. Configuration Helper Pattern

```typescript
import testData from '../settings/test-data.json';
import apiEndpoints from '../settings/api-endpoints.json';

class ConfigHelper {
    env: string;
    region: string;
    tenant: string;
    customDomain?: string;

    constructor(env: string, region: string, tenant: string, customDomain?: string) {
        this.setEnv(env);
        this.setRegion(region);
        this.setTenant(tenant);
        this.customDomain = customDomain;
    }

    setEnv(env: string) {
        if (!env) throw new Error('Environment is not defined');
        this.env = env;
    }

    setRegion(region: string) {
        if (!region) throw new Error('Region is not defined');
        this.region = region;
    }

    setTenant(tenant: string) {
        if (!tenant) throw new Error('Tenant is not defined');
        this.tenant = tenant;
    }

    getEnv() { return this.env; }
    getRegion() { return this.region; }
    getTenant() { return this.tenant; }

    // Get test data for current tenant/region
    getTestData() {
        const key = `${this.tenant}_${this.region.toUpperCase()}`;
        if (!testData[this.tenant]?.[key]) {
            throw new Error(`Test data for ${key} not found`);
        }
        return testData[this.tenant][key];
    }

    // Get base URL for application
    getBaseUrl() {
        if (!environmentConfig[this.env]) {
            throw new Error(`Config for environment ${this.env} not found`);
        }
        
        // Handle dynamic domains (e.g., preview/review environments)
        if (this.customDomain && this.env.includes('preview')) {
            const template = environmentConfig[this.env].baseUrl[this.tenant]?.[this.region];
            return template?.replace('{{CUSTOM_DOMAIN}}', this.customDomain);
        }
import { APIRequestContext } from '@playwright/test';
import configHelper from './configHelper';

class ApiServiceA {
    // Create a new order via API
    async createOrder(
        request: APIRequestContext, 
        userId: string, 
        productId: string,
        quantity: number = 1
    ) {
        const response = await request.post(
            `${configHelper.getApiEndpoint('serviceA')}/api/v1/orders`,
            {
                headers: {
                    'Authorization': `Bearer ${await this.getAuthToken(request)}`,
                    'Content-Type': 'application/json'
                },
                data: {
                    userId,
                    productId,
                    quantity,
                    createdAt: new Date().toISOString()
                }
            }
        );
        
        if (!response.ok()) {
            throw new Error(`Failed to create order: ${response.status()}`);
        }
        
        return response.json();
    }
}

export default new ApiServiceA();
```

#### Data Generator Pattern
```typescript
import { APIRequestContext } from '@playwright/test';
import configHelper from './configHelper';
import moment from 'moment';

class DataGenerator {
    // Generate test user
    async createTestUser(
        request: APIRequestContext,
        userType: 'standard' | 'premium' | 'admin' = 'standard'
    ) {
        const randomId = Math.floor(Math.random() * 90000) + 10000;
        
        const response = await request.post(
            `${configHelper.getApiEndpoint('userService')}/api/v1/users`,
            {
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${configHelper.getAuthConfig().adminToken}`
                },
                data: {
                    email: `test.user${randomId}@example.com`,
                    firstName: 'Test',
                    lastName: 'User',
                    userType,
                    createdAt: new Date().toISOString()
                }
            }
        );
        
        if (!response.ok()) {
            throw new Error(`Failed to create user: ${response.status()}`);
        }
        
        const userData = await response.json();
        return {
            userId: userData.id,
            email: userData.email,
            token: userData.accessToken
        };
    }

    // Generate test product
    async createTestProduct(
        request: APIRequestContext,
        options: {
import { APIRequestContext, Page } from '@playwright/test';
import BasePage from '../../pages/basePage';
import configHelper from './configHelper';
import apiServiceA from './apiServiceA';
import dataGenerator from './dataGenerator';
import authHelper from './authHelper';

// Setup authenticated user session
async function setupAuthenticatedUser(
    request: APIRequestContext,
    { page, userType = 'standard', autoNavigate = true }
): Promise<{ page: Page; userId: string; token: string }> {
    // 1. Create test user
    const { userId, email, token } = await dataGenerator.createTestUser(request, userType);
    
    // 2. Get authentication token
    const authToken = await authHelper.login(request, email);
    
    // 3. Setup page with authenticated session
    if (autoNavigate) {
        await setupAuthenticatedPage(page, authToken);
    }
    
    return { page, userId, token: authToken };
}

// Create test order with pre-setup
async function createTestOrder(
    request: APIRequestContext,
    { page, productId, userId, quantity = 1 }
): Promise<{ page: Page; orderId: string }> {
    // 1. Create order via API
    const orderId = await apiServiceA.createOrder(request, userId, productId, quantity);
    
    // 2. Get order details
    const orderDetails = await apiServiceA.getOrder(request, orderId);
    
    // 3. Navigate to order page
    await page.goto(`${configHelper.getBaseUrl()}/orders/${orderId}`);
    await page.waitForLoadState('networkidle');
    
    return { page, orderId };
}

// Setup page with authentication
async function setupAuthenticatedPage(
    page: Page, 
    authToken: string,
    additionalContext?: Record<string, any>
): Promise<void> {
    const basePage = new BasePage(page);
    
    // Handle common UI elements
    await basePage.handleModal();
    await basePage.handleNotification();

    // Setup request interception
    await page.route('**/*', async (route, request) => {
        const headers = { ...request.headers() };
        
        // Add auth header to API calls
        if (request.url().includes('/api/')) {
            headers['Authorization'] = `Bearer ${authToken}`;
        }
        
        // Remove auth from static assets
        if (request.url().match(/\.(jpg|jpeg|png|gif|css|js)$/)) {
            delete headers['authorization'];
        }
        
        route.continue({ headers });
    });
Complete purchase flow as authenticated user @smoke @staging', async ({ 
    page, 
    configHelper, 
    setupAuthenticatedUser, 
    pages 
}) => {
    // 1. Setup authenticated user
    const { userId } = await setupAuthenticatedUser({ 
        page, 
        userType: 'standard' 
    });
    
    // 2. Get test data
    const testData = configHelper.getTestData();
    const searchQuery = testData.products.featured.name;
    
    // 3. Execute test steps using page objects
    await pages.searchPage.search(searchQuery);
    await pages.searchPage.sortBy('price-asc');
    await pages.searchPage.selectProductByIndex(0);
    
    await pages.productPage.addToCart();
    await pages.productPage.viewCart();
    
    await pages.cartPage.proceedToCheckout();
    
    await pages.checkoutPage.fillShippingInfo({
        firstName: testData.user.firstName,
        lastName: testData.user.lastName,
        address: testData.user.address,
        city: testData.user.city,
        zipCode: testData.user.zipCode
    });
});
```

#### Test Data Structure (`test-data.json`)
```json
{
  "tenant1": {
    "us_US": {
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
        "zipCode": "10001",
        "phone": "+1-555-0123"
      },
      "payment": {
        "cards": {
          "visa": {
            "number": "4111111111111111",
            "expiry": "12/25",
            "cvv": "123"
          }
        }
      },
      "guest": {
        "email": "guest@example.com"
      }
    }
  }
}
```

#### Environment Configuration (`environment-config.json`)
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
  "preview": {
    "baseUrl": {
      "tenant1": {
        "us": "https://{{CUSTOM_DOMAIN}}-tenant1.example.com"
      }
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

#### API Endpoints Configuration (`api-endpoints.json`)
```json
{
  "dev": {
    "serviceA": {
      "tenant1": {
        "us": "https://api-dev.example.com/service-a",
        "eu": "https://api-dev.example.eu/service-a"
      }
    },
    "userService": {
      "tenant1": {
        "us": "https://api-dev.example.com/users"
      }
    },
    "productService": {
      "tenant1": { (environment, tenant, region)
   - API wrappers (service clients)
   - Page object instances (auto-instantiated)
   - Test setup functions (auth, data creation)

### Step 4: Implement Page Objects
1. Create base `BasePage` with reusable utilities:
   - API wait methods
   - Route mocking capabilities
   - Common UI element handlers
2. Create feature-specific page classes based on your application (HomePage, SearchPage, CartPage, etc.)
3. don't Use LOCATOR constants for selector management (user will define based on your application's actual selectors)
4. Implement waiting and interaction methods appropriate for your application
5. Use consistent selector strategies (data-testid, role-based, or application-specific patterns)

### Step 5: Build API Wrappers
1. Create API client classes for each service (apiServiceA, apiServiceB, etc.)
2. Use Playwright's `APIRequestContext`
3. Implement authentication and token management
4. Add error handling for API responses
5. Create response validators

### Step 6: Create Test Helpers
1. Implement flow initialization functions (setupAuthenticatedUser, createTestOrder, etc.)
2. Create session setup utilities (authenticated, guest)
3. Add route interception handlers
4. Build reusable test data generators (users, products, orders)s.language.toUpperCase()}`
            ];
            return original.replace('CI_ENVIRONMENT_SLUG', this.domain);
        }
        return exchangeDomain[this.env]?.exchange?.[this.brand]?.[
            this.country + `_${this.language.toUpperCase()}`
        ];
    }
}

export default new ConfigHelper(
    process.env.brand || '',
    process.env.country || '',
    process.env.language || '',
    process.env.env || '',
    process.env.domain || ''
);
```

### 6. API Integration Pattern

#### API Wrapper Classes
```typescript
class Exchange {
    async createExchangeOrder(
        request: APIRequestContext, 
        voucherId: string, 
        boxid: number
    ) {
        const response = await request.post(
            `${configHelper.getExchangeDomain()}/api/rest/exchange/v1/orders`,
            {
                headers: {
                    'Authorization': `Basic ${Buffer.from('admin:admin').toString('base64')}`,
                    'Content-Type': 'application/json'
                },
                data: {
                    customerId: 99999,
                    code: voucherId,
                    pimId: boxid.toString(),
                    // ... other fields
                }
            }
        );
        return response.headers()['location'].split('/').pop();
    }
}

export default new Exchange();
```
import { test, expect } from '../utils/fixtures/base';

test('User can filter and purchase product @smoke @regression', async ({ 
    page, 
    configHelper, 
    setupAuthenticatedUser, 
    pages 
}) => {
    // Setup authenticated session
    const { userId } = await setupAuthenticatedUser({ page, userType: 'premium' });
    
    // Get test data
    const testData = configHelper.getTestData();
    
    // Execute test flow
    await pages.searchPage.search(testData.products.featured.name);
    await pages.searchPage.sortBy('price-asc');
    await pages.searchPage.selectProductByIndex(0);
    await pages.productPage.addToCart();
    
    // Verify cart
    const cartTotal = await pages.cartPage.getTotal();
    expect(cartTotal).toBeGreaterThan(0);
});
```

### Adding a New Page Object
```typescript
import { Page } from '@playwright/test';

export default class NewPage {
    LOCATOR = {
        // Define your application-specific locators here
        // Use patterns like:
        // mainButton: '[data-testid="main-button"]',
        // inputField: '[data-testid="input-field"]',
    }
    
    page: Page
    constructor(page: Page) {
        this.page = page;
    }

    async navigateTo() {
        // Navigate to your page
        await this.page.goto('/your-page-path');
        await this.page.waitForLoadState('networkidle');
    }

    async performAction(data: { field1?: string; field2?: string }) {
        // Implement your page-specific actions
        await this.page.click(this.LOCATOR.mainButton);
        
        if (data.field1) { with TypeScript
- ✅ Environment-based configuration (dev, staging, prod)
- ✅ Multi-tenant/region support
- ✅ Page Object Model (POM) with base page
- ✅ API integration with Playwright's request context
- ✅ Reusable test setup helpers (auth, data generation)
- ✅ Dynamic domain/URL management
- ✅ Token/authentication handling
- ✅ Route interception and mocking
- ✅ Auto-retry configuration
- ✅ Comprehensive HTML and list reporters
- ✅ Tag-based test filtering (@smoke, @regression, etc.)
- ✅ Parallel execution support
- ✅ Screenshot and trace on failure
- ✅ Flexible selector patterns with fallbacks
- ✅ Centralized test data management
- ✅ Modular and scalable architecture

## Customization Tips

1. **Adapt to Your Domain**: Replace generic names (tenant, region) with your specific context (brand, country, team, etc.)
2. **Add Custom Helpers**: Create domain-specific helper functions in `utils/lib/`
3. **Extend Base Page**: Add project-specific common methods to BasePage
4. **Define Locators**: Discover and define selectors based on your actual application structure:
   - Use browser DevTools to inspect elements
   - Prefer stable selectors (data-testid, role-based, aria-labels)
   - Avoid brittle selectors (class names, complex CSS paths)
   - Document selector patterns for team consistency
5. **API Integration**: Map your backend services to API wrapper classes
6. **Test Data**: Structure test data JSON files to match your application's entities
7. **Environment Config**: Add your specific environments (local, CI, UAT, etc.)

## Conclusion

This framework provides a generic, scalable, maintainable, and type-safe approach to E2E testing with Playwright. It combines the power of custom fixtures, POM design pattern, API integration, and environment-aware configuration to create a robust testing solution that can be adapted to any web applica
    }
}
```

### Adding a New API Wrapper
```typescript
import { APIRequestContext } from '@playwright/test';
import configHelper from './configHelper';

class ProductService {
    // Get product details
    async getProduct(request: APIRequestContext, productId: string) {
        const response = await request.get(
            `${configHelper.getApiEndpoint('productService')}/api/v1/products/${productId}`,
            {
                headers: {
                    'Content-Type': 'application/json'
                }
            }
        );
        
        if (!response.ok()) {
            throw new Error(`Failed to get product: ${response.status()}`);
        }
        
        return response.json();
    }

    // Search products
    async searchProducts(request: APIRequestContext, query: string, filters?: Record<string, any>) {
        const url = new URL(`${configHelper.getApiEndpoint('productService')}/api/v1/products/search`);
        url.searchParams.set('q', query);
        
        if (filters) {
            Object.entries(filters).forEach(([key, value]) => {
                url.searchParams.set(key, String(value));
            });
        }
        
        const response = await request.get(url.toString());
        return response.json();
    }

    // Update product price
    async updateProductPrice(request: APIRequestContext, productId: string, newPrice: number) {
        const response = await request.patch(
            `${configHelper.getApiEndpoint('productService')}/api/v1/products/${productId}`,
            {
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${configHelper.getAuthConfig().adminToken}`
                },
                data: { price: newPrice }
            }
        );
        
        return response.json();
    }
}

export default new ProductchangeWithShire(
    request: APIRequestContext,
    { page, boxId, boxPrice, exchangePrice = 0, 
      grossMarginExpectationPercent = 0, nearlyExpired = false }
): Promise<{ page: Page }> {
    // 1. Generate voucher
    const [voucherId, confirmationCode] = await voucher.getVoucherUrl(
        request, boxId, boxPrice, exchangePrice, 
        grossMarginExpectationPercent, nearlyExpired
    );
    
    // 2. Login to Shire API
    const loginToken = await shire.login(request);
    
    // 3. Register voucher
    await shire.registerVoucher(request, loginToken, voucherId, confirmationCode);
    
    // 4. Start exchange
    const exchangeToken = await shire.startExchange(request, loginToken, voucherId);
    
    // 5. Create order
    const orderId = await exchange.createExchangeOrder(request, voucherId, boxId);
    
    // 6. Setup page with token
    await setContent(page, exchangeToken, orderId);
    
    return { page };
}

async function setContent(
    page: Page, 
    exchangeToken: string, 
    orderId: string,
    isRenew?: boolean
): Promise<{ page: Page }> {
    const commonPage = new CommonPage(page);
    await commonPage.handleGuidedPopup();
    await commonPage.handleToastMessage();

    // Route modification for specific domains
    await page.route('**/*', async (route, request) => {
        const headers = { ...request.headers() };
        if (request.url().includes('media.smartbox.com')) {
            delete headers['authorization'];
        }
        route.continue({ headers });
    });

    const flow = isRenew ? 'exchange/renew' : 'exchange';
    
    // Auto-submit form to start flow
    page.setContent(`
        <form id="postForm" method="POST" 
              action="${configHelper.getExchangeDomain()}/${flow}/start/${orderId}">
            <input type="hidden" name="token" value="${exchangeToken}" />
            <input type="hidden" name="is_app_view" value="false" />
        </form>
        <script>document.getElementById('postForm').submit();</script>
    `);
    
    await page.waitForTimeout(500);
    await page.waitForLoadState('networkidle');
    return { page };
}
```

### 8. Test Writing Pattern

#### Using Fixtures in Tests
```typescript
import { test, expect } from '../utils/fixtures/base';

test('Free exchange flow @preprod @fr', async ({ 
    page, 
    configHelper, 
    startExchangeWithoutShire, 
    uiPages 
}) => {
    // 1. Get test data
    const boxId = configHelper.getBrandTestData().boxes.stay.boxId;
    const boxPrice = configHelper.getBrandTestData().boxes.stay.boxPrice;
    
    // 2. Setup exchange via fixture
    await startExchangeWithoutShire({ 
        page, 
        boxId, 
        boxPrice, 
        exchangePrice: boxPrice 
    });
    
    // 3. Execute test steps using page objects
    await uiPages.searchPage.sortBy('price.asc');
    await uiPages.searchPage.selectFreeBox();
    await uiPages.detailPage.selectBox();
    await uiPages.checkoutPage.selectBoxType(false);
    await uiPages.checkoutPage.fillCutomerInfo();
    await uiPages.checkoutPage.clickCheckout();
    
    // 4. Assertions
    expect(await uiPages.confirmationPage.getConfirmationCode()).toMatch(/.+/);
});
```

### 9. JSON Configuration Pattern

#### Brand Test Data Structure
```json
{
  "sbx": {
    "FR_FR": {
      "boxes": {
        "stay": {
          "boxId": 123456,
          "boxPrice": 89.90
        }
      },
      "beneficiary": {
        "firstname": "Test",
        "lastname": "User",
        "billingAddressLine1": "123 Test St",
        "billingAddressPostcode": "75001",
        "billingAddressCity": "Paris",
        "store": "FRFR_SBX",
        "currency": "eur"
      }
    }
  }
}
```

#### Environment Domain Mapping
```json
{
  "ie1-preprod": {
    "exchange": {
      "sbx": {
        "FR_FR": "https://preprod-exchange.smartbox.com"
      }
    }
  },
  "ie1-review-pp": {
    "exchange": {
      "sbx": {
        "FR_FR": "https://CI_ENVIRONMENT_SLUG-exchange.smartbox.com"
      }
    }
  }
}
```

### 10. Dependencies and Setup

#### Required Packages
```json
{
  "devDependencies": {
    "@playwright/test": "^1.56.0",
    "@types/crypto-js": "^4.2.2",
    "@types/node": "^24.2.1"
  },
  "dependencies": {
    "crypto-js": "^4.2.0",
    "moment": "^2.30.1"
  }
}
```

## Implementation Guide

### Step 1: Initial Setup
1. Install Playwright: `npm install -D @playwright/test`
2. Install additional dependencies: `npm install moment crypto-js`
3. Install types: `npm install -D @types/node @types/crypto-js`
4. Initialize browsers: `npx playwright install`

### Step 2: Create Configuration
1. Create `playwright.config.ts` with timeout, retry, and reporter settings
2. Create `utils/settings/` directory with JSON config files
3. Create `utils/lib/configHelper.ts` for environment management

### Step 3: Build Fixtures
1. Create `utils/fixtures/base.ts` with custom fixture extensions
2. Define type-safe fixtures for:
   - Config helpers
   - API wrappers
   - Page object instances
   - Test setup functions

### Step 4: Implement Page Objects
1. Create base `BasePage` with reusable utilities:
   - API wait methods
   - Route mocking capabilities
   - Common UI element handlers
2. Create feature-specific page classes based on your application (HomePage, SearchPage, CartPage, etc.)
3. Use LOCATOR constants for selector management (define based on your application's actual selectors)
4. Implement waiting and interaction methods appropriate for your application
5. Use consistent selector strategies (data-testid, role-based, or application-specific patterns)

### Step 5: Build API Wrappers
1. Create API client classes (exchange, voucher, shire)
2. Use Playwright's `APIRequestContext`
3. Implement authentication and token management
4. Add error handling for API responses

### Step 6: Create Test Helpers
1. Implement flow initialization functions (startExchangeWithShire, etc.)
2. Create page content injection utilities
3. Add route interception handlers
4. Build reusable test data generators

### Step 7: Write Tests
1. Import custom test and expect from fixtures
2. Use destructured fixtures in test parameters
3. Leverage page object methods for interactions
4. Add tags for test filtering (@preprod, @review, etc.)

### Step 8: Configure Scripts
1. Add environment-specific npm scripts
2. Use environment variables for brand/country/language
3. Configure grep patterns for test filtering
4. Set retry and worker counts

## Best Practices

1. **Separation of Concerns**
   - Page objects handle UI interactions
   - API wrappers handle backend calls
   - Fixtures provide test setup
   - Tests focus on business logic

2. **Type Safety**
   - Use TypeScript for all files
   - Define explicit types for fixtures
   - Type API responses and page parameters

3. **Reusability**
   - Create generic helper functions
   - Use fixtures for common setup
   - Share page objects across tests
   - Centralize configuration management

4. **Maintainability**
   - Use LOCATOR constants in page objects
   - Keep selectors in one place
   - Version control configuration files
   - Document complex flows

5. **Scalability**
   - Environment-based configuration
   - Multi-brand/country support
   - Parallel execution capability
   - Modular architecture

6. **Error Handling**
   - Add meaningful error messages
   - Validate API responses
   - Handle dynamic content (toasts, popups)
   - Use appropriate waits and timeouts

## Usage Examples

### Creating a New Test
```typescript
test('My new test @tag', async ({ 
    page, 
    configHelper, 
    startExchangeWithShire, 
    uiPages 
}) => {
    const testData = configHelper.getBrandTestData();
    await startExchangeWithShire({ 
        page, 
        boxId: testData.boxes.stay.boxId,
        boxPrice: testData.boxes.stay.boxPrice 
    });
    await uiPages.searchPage.selectFreeBox();
    // ... test steps
});
```

### Adding a New Page Object
```typescript
import { Page } from '@playwright/test';

export default class NewPage {
    LOCATOR = {
        // Define your application-specific locators here
        // Use patterns like:
        // mainButton: '[data-testid="main-button"]',
        // inputField: '[data-testid="input-field"]',
    }
    
    page: Page
    constructor(page: Page) {
        this.page = page;
    }

    async performAction() {
        // Implement your page-specific actions
        await this.page.click(this.LOCATOR.mainButton);
    }
}
```

### Adding a New API Wrapper
```typescript
class NewService {
    async doSomething(request: APIRequestContext, param: string) {
        const response = await request.post(
            `${configHelper.getServiceDomain()}/endpoint`,
            { data: { param } }
        );
        return response.json();
    }
}

export default new NewService();
```

## Key Features

- ✅ Type-safe custom fixtures
- ✅ Environment-based configuration
- ✅ Multi-brand/country support
- ✅ Page Object Model (POM)
- ✅ API integration with Playwright
- ✅ Reusable test setup helpers
- ✅ Dynamic domain management
- ✅ Token/authentication handling
- ✅ Route interception
- ✅ Auto-retry configuration
- ✅ Comprehensive reporting
- ✅ Tag-based test filtering

## Conclusion

This framework provides a scalable, maintainable, and type-safe approach to E2E testing with Playwright. It combines the power of custom fixtures, POM design pattern, API integration, and environment-aware configuration to create a robust testing solution.
