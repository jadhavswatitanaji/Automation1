# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: LoginPageTest\loginDataDriver.spec.js >> Data driven test for performance
- Location: tests\LoginPageTest\loginDataDriver.spec.js:6:3

# Error details

```
TimeoutError: locator.click: Timeout 15000ms exceeded.
Call log:
  - waiting for getByRole('button', { name: 'Login' })
    - locator resolved to <input type="submit" value="Login" id="login-button" name="login-button" data-test="login-button" class="submit-button btn_action"/>
  - attempting click action
    - waiting for element to be visible, enabled and stable

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - generic [ref=e4]: Swag Labs
  - main [ref=e5]:
    - form "Login" [ref=e9]:
      - textbox "Username" [ref=e11]: performance_glitch_user
      - textbox "Password" [active] [ref=e13]: secret_sauce
      - button "Login" [ref=e15] [cursor=pointer]
    - generic [ref=e17]:
      - generic [ref=e18]:
        - heading "Accepted usernames are:" [level=4] [ref=e19]
        - text: standard_userlocked_out_userproblem_userperformance_glitch_usererror_uservisual_user
      - generic [ref=e20]:
        - heading "Password for all users:" [level=4] [ref=e21]
        - text: secret_sauce
```

# Test source

```ts
  1   | import { logger } from "../utils/logging/logger.js";
  2   | import { test, expect } from "@playwright/test";
  3   | 
  4   | /**
  5   |  * BasePage - parent class for all Page Objects.
  6   |  * Contains reusable, generic wrappers around Playwright actions
  7   |  * so that child pages stay clean and DRY.
  8   |  */
  9   | class BasePage {
  10  |   /**
  11  |    * @param {import('@playwright/test').Page} page
  12  |    */
  13  |   constructor(page) {
  14  |     this.page = page;
  15  |   }
  16  | 
  17  |   /* ===== NAVIGATION ===== */
  18  | 
  19  |   /**
  20  |    * @author Ranjeet
  21  |    * Navigate to a relative or absolute path.
  22  |    * @param {string} path
  23  |    */
  24  |   async goto(path = "/") {
  25  |     await this.page.goto(path);
  26  |     // logger.info(`Navigated to: ${this.page.url()}`);
  27  |   }
  28  | 
  29  |   /** Reload the current page. */
  30  |   async reload() {
  31  |     await this.page.reload();
  32  |     logger.info(`Reloaded page: ${this.page.url()}`);
  33  |   }
  34  | 
  35  |   /** Go back in browser history. */
  36  |   async goBack() {
  37  |     await this.page.goBack();
  38  |     logger.info(`Went back to: ${this.page.url()}`);
  39  |   }
  40  | 
  41  |   /** Go forward in browser history. */
  42  |   async goForward() {
  43  |     await this.page.goForward();
  44  |     logger.info(`Went forward to: ${this.page.url()}`);
  45  |   }
  46  | 
  47  |   /* ===== CORE INTERACTIONS ===== */
  48  | 
  49  |   /**
  50  |    * Click an element identified by a locator string or Locator.
  51  |    * @param {string|import('@playwright/test').Locator} locator
  52  |    */
  53  |   async click(locator) {
  54  |     const element = this._resolve(locator);
  55  | 
  56  |     await element.waitFor({ state: "visible" });
> 57  |     await element.click();
      |                   ^ TimeoutError: locator.click: Timeout 15000ms exceeded.
  58  |     logger.info(`Clicked on: ${this._describe(locator)}`);
  59  |   }
  60  | 
  61  |   /**
  62  |    * Force-click an element (bypasses actionability checks).
  63  |    * @param {string|import('@playwright/test').Locator} locator
  64  |    */
  65  |   async forceClick(locator) {
  66  |     await this._resolve(locator).click({ force: true });
  67  |     logger.info(`Force-clicked on: ${this._describe(locator)}`);
  68  |   }
  69  | 
  70  |   /**
  71  |    * Double-click an element.
  72  |    * @param {string|import('@playwright/test').Locator} locator
  73  |    */
  74  |   async doubleClick(locator) {
  75  |     await this._resolve(locator).dblclick();
  76  |     logger.info(`Double-clicked on: ${this._describe(locator)}`);
  77  |   }
  78  | 
  79  |   /**
  80  |    * Right-click (context menu) an element.
  81  |    * @param {string|import('@playwright/test').Locator} locator
  82  |    */
  83  |   async rightClick(locator) {
  84  |     await this._resolve(locator).click({ button: "right" });
  85  |     logger.info(`Right-clicked on: ${this._describe(locator)}`);
  86  |   }
  87  | 
  88  |   /**
  89  |    * Type text character-by-character (simulates real typing).
  90  |    * @param {string|import('@playwright/test').Locator} locator
  91  |    * @param {string} text
  92  |    * @param {number} delay ms between keystrokes
  93  |    */
  94  |   async type(locator, text, delay = 50) {
  95  |     await this._resolve(locator).pressSequentially(text, { delay });
  96  |     logger.info(`Typed text into: ${this._describe(locator)}`);
  97  |   }
  98  | 
  99  |   /**
  100 |    * Clear an input field.
  101 |    * @param {string|import('@playwright/test').Locator} locator
  102 |    */
  103 |   async clear(locator) {
  104 |     await this._resolve(locator).clear();
  105 |     logger.info(`Cleared field: ${this._describe(locator)}`);
  106 |   }
  107 | 
  108 |   /**
  109 |    * Press a keyboard key on an element (e.g. 'Enter', 'Tab').
  110 |    * @param {string|import('@playwright/test').Locator} locator
  111 |    * @param {string} key
  112 |    */
  113 |   async pressKey(locator, key) {
  114 |     await this._resolve(locator).press(key);
  115 |     logger.info(`Pressed ${key} on: ${this._describe(locator)}`);
  116 |   }
  117 | 
  118 |   /**
  119 |    * Hover over an element.
  120 |    * @param {string|import('@playwright/test').Locator} locator
  121 |    */
  122 |   async hover(locator) {
  123 |     await this._resolve(locator).hover();
  124 |     logger.info(`Hovered over: ${this._describe(locator)}`);
  125 |   }
  126 | 
  127 |   /**
  128 |    * Drag one element and drop it onto another.
  129 |    * @param {string|import('@playwright/test').Locator} source
  130 |    * @param {string|import('@playwright/test').Locator} target
  131 |    */
  132 |   async dragAndDrop(source, target) {
  133 |     await this._resolve(source).dragTo(this._resolve(target));
  134 |     logger.info(
  135 |       `Dragged ${this._describe(source)} to ${this._describe(target)}`,
  136 |     );
  137 |   }
  138 | 
  139 |   /* ===== CHECKBOX / RADIO ===== */
  140 | 
  141 |   /** Check a checkbox/radio if not already checked. */
  142 |   async check(locator) {
  143 |     await this._resolve(locator).check();
  144 |     logger.info(`Checked: ${this._describe(locator)}`);
  145 |   }
  146 | 
  147 |   /** Uncheck a checkbox if checked. */
  148 |   async uncheck(locator) {
  149 |     await this._resolve(locator).uncheck();
  150 |     logger.info(`Unchecked: ${this._describe(locator)}`);
  151 |   }
  152 | 
  153 |   /** Whether a checkbox/radio is checked. */
  154 |   async isChecked(locator) {
  155 |     return this._resolve(locator).isChecked();
  156 |   }
  157 | 
```