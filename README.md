# Selenium + Python sample

Public QA sample. This is a small Selenium + pytest suite against the public [SauceDemo](https://www.saucedemo.com) demo store. It is not client work, and it does not include client code or private credentials.

The suite uses Page Object Model classes, pytest fixtures, pytest-html and Allure results, and a GitHub Actions workflow that runs the tests in headless Chrome.

[![Selenium Tests](https://github.com/rannwot/selenium-python-framework/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/rannwot/selenium-python-framework/actions/workflows/ci.yml)

## What it covers

15 pytest checks:

- Login: valid user, invalid credentials, locked-out user, empty password
- Inventory: sort by name and price, add a product to the cart
- Checkout: single-item order, multi-item order, missing shipping fields

`features/checkout.feature` describes the same checkout journeys in Gherkin. It is documentation only. There is no Behave or pytest-bdd runner, so CI executes the pytest files under `tests/`.

## Project structure

```
├── .github/workflows/ci.yml   # GitHub Actions pipeline
├── features/
│   └── checkout.feature       # Gherkin notes for the checkout journeys
├── pages/                     # Page Object Model
│   ├── base_page.py
│   ├── login_page.py
│   ├── inventory_page.py
│   ├── cart_page.py
│   └── checkout_page.py
├── tests/
│   ├── conftest.py            # Fixtures (driver, logged-in session)
│   ├── test_login.py
│   ├── test_search.py
│   └── test_checkout.py
├── utils/config.py            # Public SauceDemo URL and demo accounts
├── pytest.ini
└── requirements.txt
```

## Prerequisites

- Python 3.10+
- Google Chrome

## Setup

Create a virtual environment, then install dependencies:

```bash
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Run tests

```bash
# Headed (visible browser)
pytest

# Headless
pytest --headless

# One suite
pytest tests/test_login.py -v
```

Reports are written after the run:

| Report | Location |
|--------|----------|
| pytest-html | `reports/report.html` |
| Allure raw results | `reports/allure-results/` |

### View the Allure report locally

Install the [Allure command-line tool](https://allurereport.org/docs/install/), then:

```bash
allure serve reports/allure-results
```

On macOS you can also use `brew install allure`.

## CI

GitHub Actions runs `.github/workflows/ci.yml` on push and on pull requests into `main`:

1. Installs Chrome, ChromeDriver, and Python dependencies
2. Runs the pytest suite headlessly
3. Uploads pytest-html and Allure results as artifacts

Open the **Actions** tab, select a run, and download reports from **Artifacts**.

## Why SauceDemo?

[SauceDemo](https://www.saucedemo.com) is a public demo shop used for automation practice. The accounts in `utils/config.py` are the well-known SauceDemo demo logins, including `standard_user` / `secret_sauce`.
