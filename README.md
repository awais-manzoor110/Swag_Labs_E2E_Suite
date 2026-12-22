# Swag Labs E2E Suite

An end-to-end checkout test for the [Swag Labs](https://www.saucedemo.com/) demo store, written in Python with Selenium, pytest and the Page Object Model.

The test logs in, adds a product to the cart, fills in the checkout form, checks the order total and verifies the confirmation message.

## Structure

```
pageObjects/    login, homepage and checkout page objects
testdata/       customer details used in the checkout form
tests/          test_login.py and the browser fixture (conftest.py)
utilities/      base class that applies the browser fixture
```

## Setup

You need Python 3.10 or later and Chrome, Firefox or Edge.

```sh
git clone https://github.com/awais-manzoor110/Swag_Labs_E2E_Suite.git
cd Swag_Labs_E2E_Suite
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the environment with `.venv\Scripts\activate`.

## Run

From the repository root:

```sh
pytest tests
```

Chrome is the default and runs headless. To use another browser, which opens a visible window:

```sh
pytest tests --browser_name firefox
pytest tests --browser_name Edge
```

The login is the public demo account that Swag Labs shows on its own login page.
