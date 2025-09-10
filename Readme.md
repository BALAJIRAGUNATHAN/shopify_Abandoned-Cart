# Shopify Checkout Abandonment Automation (Python + Playwright)

This script automates a test purchase process on a Shopify storefront and simulates an **abandoned cart**. It:
1. Navigates through the Shopify checkout flow (from password page to checkout page).
2. Fills out the contact and shipping details with random data.
3. **Stops before the payment step**, simulates an abandoned cart, and waits for 20 seconds.
4. Saves a screenshot of the abandoned cart in the `checkout_result/` folder.
5. Closes the browser after waiting.

> ⚠️ **For Testing Only**  
> This script is intended for use on Shopify test stores and should **not** be run on production stores. You should only use this against development or staging environments with a test payment gateway enabled (e.g., Shopify's "Bogus Gateway" or Shopify Payments in **test mode**).

---

## Requirements

Before running the script, ensure that you have the following installed:

### 1. Python 3.9+

Verify that Python is installed by running:

```bash


python3 --version

python3 -m venv venv
source venv/bin/activate


pip install playwright
python -m playwright install

source venv/bin/activate

python cart.py
