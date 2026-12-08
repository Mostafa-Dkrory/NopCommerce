# nopCommerce storefront test automation

UI test automation for the public [nopCommerce demo store](https://demo.nopcommerce.com/), written in Java with Selenium WebDriver and TestNG, using the Page Object Model. The tests cover the main storefront flows a customer goes through: registering, logging in and out, browsing categories, searching, switching currency, following the footer's social links, and using the shopping cart. An end-to-end test runs a full purchase, from registration to the order confirmation message, on Chrome and Edge in parallel. Results can be viewed as an Allure report. Built in 2024 as a practice project.

## What is tested

Two TestNG suites define what runs. `TestNG.xml` holds the feature tests on Chrome. `E2E.xml` holds the end-to-end purchase on Chrome and Edge.

| Area | Test class | What it checks |
| --- | --- | --- |
| Registration | `RegisterModuleTest` | Registers a new account with random data and checks the "Your registration completed" message. |
| Login | `LoginModuleTest` | Logs in with the account just registered, then logs out. Wrong credentials, an empty email and an empty password each show an error. |
| Categories | `CategoryModuleTest` | Each of the 7 top-menu categories (Computers, Electronics, Apparel, Digital downloads, Books, Jewelry, Gift Cards) opens a page with the matching title. Driven by a TestNG `@DataProvider`. |
| Search | `SearchModuleTest` | Searching for "computer" returns at least one product with that word in its title. A search with no matches shows the "no result" message. Each of 15 popular tags opens a results page for that tag. |
| Home page | `HomeModuleTest` | Switching the currency to Euro or US Dollar shows prices with that currency's symbol. The Facebook, Twitter, YouTube and RSS links open the expected pages. |
| Shopping cart | `ShoppingCartModuleTest` | Adds a product from the home page and checks that it is the product in the cart. Then removes it and checks that the cart is empty. |
| End to end | `E2EModuleTest` | Registers, logs in, adds a product to the cart, accepts the terms of service and checks out. Checkout enters a billing address, keeps the default shipping and payment options, confirms the order, and checks "Your order has been successfully processed!". |

`WishlistModuleTest` (add a product to the wishlist, then remove it) is in the code but commented out of `TestNG.xml`, so it does not run.

When a test fails, `BaseTest` takes a screenshot and logs the failure with Log4j 2.

## Tech stack

- Java 11, Maven
- Selenium WebDriver 4 (Chrome and Edge in the suites; `BaseTest` also accepts Firefox)
- TestNG 7: XML suites, suite parameters, data providers, test dependencies, parallel tests
- Page Object Model, with explicit waits in a shared base page class
- JavaFaker for random user and address data
- Log4j 2 for logging
- Allure (the `allure-testng` adapter, plus the Allure command line from npm)

## Project structure

```
.
├── pom.xml                      Maven build; Surefire runs TestNG.xml and E2E.xml
├── TestNG.xml                   Feature suite (Chrome)
├── E2E.xml                      End-to-end suite (Chrome and Edge, in parallel)
├── log4j2.properties            Logging configuration
├── package.json                 Allure command line (npm dev dependency)
├── NopCommerce - Demo.mp4       Demo video
├── Mostafa Medhat - NopCommerce.pptx   Project presentation
└── src
    ├── main/java
    │   ├── Base/BaseClass.java  Shared page actions: click, type, select, waits, scroll, hover, switch tabs
    │   └── Pages/               Page objects: HomePage, RegisterPage, LoginPage, SearchPage,
    │                            ShoppingCartPage, CheckOutPage, WishlistPage, Header
    └── test/java
        ├── TestModules/
        │   ├── Base/BaseTest.java   Starts and closes the browser, screenshot on failure
        │   └── <Feature>/           One test class per feature (Register, Login, Category,
        │                            Search, Home, ShoppingCart, Wishlist)
        ├── E2E/E2EModuleTest.java   Full purchase flow
        └── data/UserModel.java      Random user data (JavaFaker)
```

## How to run

You need a JDK (11 or newer), Maven, Google Chrome and Microsoft Edge. Selenium Manager, which ships with Selenium 4, finds or downloads the matching browser drivers.

```bash
git clone https://github.com/Mostafa-Dkrory/NopCommerce.git
cd NopCommerce
mvn clean test
```

`mvn clean test` runs both suites listed in `pom.xml`: `TestNG.xml` and `E2E.xml`. To run a single suite, run that XML file from IntelliJ IDEA, or keep only that file under `<suiteXmlFiles>` in `pom.xml`.

Before you run it, note the following:

- The tests run against the live demo store at `https://demo.nopcommerce.com/` (the `URL` parameter in the suite files). They need internet access and depend on that site's current pages.
- Each run registers new accounts with random data, and the end-to-end test places an order on the demo store.
- `BaseTest.captureScreenshot` saves screenshots to a fixed Windows folder. On another machine, change `screenshotDirectory` to a local path first.

## Allure report

The `allure-testng` dependency writes results to `allure-results/` in the project folder during `mvn test`. To open the report in a browser:

```bash
allure serve allure-results
```

This needs the Allure command line, which runs on Java. Install it with `npm install -g allure-commandline` (the same package this project lists in `package.json`), or on macOS with `brew install allure`.
