# How to Handle CAPTCHA With Playwright

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

This step-by-step tutorial demonstrates how to use Playwright to handle CAPTCHA challenges using Python. The tutorial will also discuss the perks of using Oxylabs’ Web Unblocker instead of the `playwright-stealth` library. 

- [What is CAPTCHA handling with Playwright?](#what-is-captcha-handling-with-playwright)
  * [1. Install dependencies](#1-install-dependencies)
  * [2. Import modules](#2-import-modules)
  * [3. Create a headless browser instance](#3-create-a-headless-browser-instance)
  * [4. Apply the playwright-stealth settings](#4-apply-the-playwright-stealth-settings)
  * [6. Take a screenshot](#6-take-a-screenshot)
  * [7. Execute and test](#7-execute-and-test)
- [Handle CAPTCHA with Web Unblocker](#handle-captcha-with-web-unblocker)
  * [1. Create an account](#1-create-an-account)
  * [2. Create API key](#2-create-api-key)
  * [3. Install the requests module](#3-install-the-requests-module)
  * [4. Import the required modules](#4-import-the-required-modules)
  * [6. Make a request](#6-make-a-request)
  * [7. Save the response](#7-save-the-response)
  * [8. Execute and check](#8-execute-and-check)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is CAPTCHA handling with Playwright?

[Playwright](https://playwright.dev/) drives a real browser from code. CAPTCHA handling in
this context means reducing how often a challenge is served in the first place — by presenting a
browser environment that looks like an ordinary one — and having a route that still works when a
challenge does appear.

This guide covers both. The first half uses the `playwright-stealth` package to configure
browser parameters that would otherwise mark the session as automated. The second half uses
[Oxylabs' Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877), where request handling is managed by the service and your
script simply asks for a URL. Neither approach solves a CAPTCHA that is presented to a human
user; the aim is reliable access to public pages.

### 1. Install dependencies
Install the Playwright library and the `playwright-stealth` package.

```pip install playwright playwright-stealth```

### 2. Import modules 
Use the synchronous version of the Playwright library for a straightforward and linear program flow.

```
from playwright.sync_api import sync_playwright
from playwright_stealth import stealth_sync
```

### 3. Create a headless browser instance
Define the `capture_screenshot()` function that encapsulates the whole code to open a headless browser instance, visit the url, and capture the screenshot. In this function, create a new `sync_playwright` instance and then use it to launch the Chromium browser in headless mode.

```
# Define the function to capture the screenshot
def capture_screenshot():
    # Create a playwright instance
    with sync_playwright() as play_wright:
        browser = play_wright.chromium.launch(headless=True)

        # Create a new context and page
        context = browser.new_context()
        page = context.new_page()
```

### 4. Apply the playwright-stealth settings
After creating the browser context, apply the `playwright-stealth` settings to the page. These settings align the headless browser with a standard browser environment, so fewer requests are challenged.

```
        # Apply the playwright-stealth settings
        stealth_sync(page)
```

5. Navigate to the page
In the next step, navigate to the target URL by specifying your required URL and navigating to it using the `goto()` page method.

```
        # Navigate to the website
        url = "http://sandbox.oxylabs.io/products"
        page.goto(url)
```

### 6. Take a screenshot
Wait for the page to load completely, take the screenshot, and close the browser.

```
        # Wait for the webpage to load completely
        page.wait_for_load_state("load")

        # Take a screenshot
        screenshot_filename = "oxylabs_screenshot.png"
        page.screenshot(path=screenshot_filename)

        # Close the browser
        browser.close()

        print("Done! You can check the screenshot...")

capture_screenshot()
```

### 7. Execute and test
Here is what our complete code looks like:

```
# Import the required modules
from playwright.sync_api import sync_playwright
from playwright_stealth import stealth_sync

# Define the function to capture the screenshot
def capture_screenshot():
    # Create a playwright instance
    with sync_playwright() as play_wright:
        browser = play_wright.chromium.launch(headless=True)

        # Create a new context and page
        context = browser.new_context()
        page = context.new_page()

        # Apply the playwright-stealth settings
        stealth_sync(page)

        # Navigate to the website
        url = "http://sandbox.oxylabs.io/products"
        page.goto(url)

        # Wait for the webpage to load completely
        page.wait_for_load_state("load")

        # Take a screenshot
        screenshot_filename = "oxylabs_screenshot.png"
        page.screenshot(path=screenshot_filename)

        # Close the browser
        browser.close()

        print("Done! You can check the screenshot...")

capture_screenshot()
```

Note: Executing the code saves the screenshot.

## Handle CAPTCHA with Web Unblocker

Oxylabs’ [Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877) employs AI techniques to help you access publicly available information behind the CAPTCHA. You just need to send a simple query and Web Unblocker will automatically choose the fastest CAPTCHA proxy, attach all essential headers, and return the response HTML from target websites that run anti-bot systems.

### 1. Create an account
To use Web Unblocker, you'll need an active subscription. You can get a paid plan [here](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877).

### 2. Create API key
After successfully creating your account, you can set your API key username and password from the dashboard. These API key credentials will be used later in the code.

### 3. Install the requests module
You should use a library that can help perform HTTP requests. We will use the `requests` to send HTTP requests to Web  Unblocker API and capture the response.

```pip install requests```

### 4. Import the required modules
In your Python script file, import the modules using the following import statement:

```import requests```

Create the `proxies` dictionary to connect to Web Unblocker and then define the `headers` dictionary that’ll instruct Web Unblocker to use JavaScript rendering. See the [documentation](https://developers.oxylabs.io/advanced-proxy-solutions/web-unblocker?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877) for more details. 

```
# Define proxy dict. Don't forget to pass your Web Unblocker credentials (username and password)
proxies = {
   "http": "http://USERNAME:PASSWORD@unblock.oxylabs.io:60000",
   "https": "http://USERNAME:PASSWORD@unblock.oxylabs.io:60000",
}

headers = {
    "X-Oxylabs-Render": "html"
}
```

### 6. Make a request
Perform your request by specifying the URL, request type, and proxy by using the following code.

```
response = requests.request(
   "GET",
   "http://sandbox.oxylabs.io/products",
   verify=False,  # Ignore the certificate
   proxies=proxies,
)
```

### 7. Save the response
Write the following code to print the response and save it in an HTML file.

```
# Print result page to stdout
print(response.text)

# Save returned HTML to result.html file
with open("result.html", "w") as f:
   f.write(response.text)
```

### 8. Execute and check
Execute the code and test the output. If the output HTML  file has actual page contents, the script successfully handled the CAPTCHA. Here is what our complete code looks like.

```
# Import the modules
import requests

# Define proxy dict. Don't forget to put your real user and pass here as well.
proxies = {
   "http": "http://USERNAME:PASSWORD@unblock.oxylabs.io:60000",
   "https": "http://USERNAME:PASSWORD@unblock.oxylabs.io:60000",
}

headers = {
    "X-Oxylabs-Render": "html"
}

response = requests.request(
   "GET",
   "http://sandbox.oxylabs.io/products",
   verify=False,  # Ignore the certificate
   proxies=proxies,
   headers=headers,
)

# Print result page to stdout
print(response.text)

# Save returned HTML to result.html file
with open("result.html", "w") as f:
   f.write(response.text)
```

And that's it! For a more detailed tutorial with images, you can check out this [article](https://oxylabs.io/blog/playwright-bypass-captcha?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877). 

## Practical use cases

| Use case | What it covers |
| --- | --- |
| Rendered page collection | Pages that only assemble their content once JavaScript has run |
| Screenshot capture | A visual record of what the page returned, which is how the examples verify the result |
| Browser parameter configuration | The `playwright-stealth` settings, and what each one changes about the browser profile |
| Managed request handling | Web Unblocker as an alternative, where CAPTCHA handling is the service's job rather than your script's |
| Dynamic site access | JavaScript rendering performed for you, so the response is the finished page |
| Comparing the two approaches | The same target fetched both ways, so the trade-off is visible rather than argued |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-unblocker/pricing?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Does `playwright-stealth` stop CAPTCHAs entirely?

No. It configures browser parameters that commonly differ between an automated and an ordinary browser session. That reduces how often a challenge is served, but it is not a guarantee, which is why the second half of this guide shows a managed alternative.

### What does Web Unblocker do differently?

It moves request handling out of your script: proxy selection, browser parameters, JavaScript rendering and retries are the service's responsibility, and you receive the finished HTML. See the [Web Unblocker documentation](https://developers.oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877).

### Do I need `verify=False` in the requests example?

Web Unblocker terminates TLS, so the certificate it presents is its own. The example disables verification for simplicity; in production, install the Oxylabs certificate and leave verification on.

### Can I use the sync and async Playwright APIs interchangeably here?

Yes. The examples use the synchronous API for a linear read, but the same calls exist on the async API if your program already runs an event loop.

## Learn more

- [Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877) and its [documentation](https://developers.oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877)
- [Handling CAPTCHA with Selenium](https://github.com/oxylabs/selenium-handle-captcha) — the same guide for Selenium and Python
- [Playwright web scraping](https://github.com/oxylabs/playwright-web-scraping)
- [Pricing](https://oxylabs.io/products/web-unblocker/pricing?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877)
- [Oxylabs documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=playwright-captcha&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
