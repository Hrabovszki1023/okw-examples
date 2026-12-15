---
source_hash: 49b2015a89b4
---

# Business Name Instead of Technical ID

| | |
|---|---|
| **Fights NOISE by** | DRY – Reference |
| **Serves mindset** | [Signal vs. NOISE](../grundlagen/signal-vs-noise.md) |
| **Applies to** | all GUI libraries (Web Selenium, Java RemoteSwing, SAP GUI) |

## Problem

Technical IDs and locators sit directly in the test case. They repeat
in every test that uses the same GUI object. When the ID changes,
every one of those tests must be adapted. The reader also sees
technology instead of business meaning: `data-test="login-button"`
says less than `Anmelden` (log in).

## Solution

The test uses only the **business name**. The technical value lives in
**exactly one** place, the YAML locator file. The business name is
used many times and refers to exactly one concrete value.

## Before / After

**Before** – technology in the test, repeated in every test:

```robot
Input Text       css:[data-test="username"]    standard_user
Input Text       css:[data-test="password"]    secret_sauce
Click Button     css:[data-test="login-button"]
```

**After** – only business names in the test:

```robot
SelectWindow    SauceDemoLogin
SetValue        Benutzer    standard_user
SetValue        Passwort    secret_sauce
ClickOn         Anmelden
```

The technical value lives once in the YAML file:

```yaml
Benutzer:
  class: okw_web_selenium.widgets.webse_textfield.WebSe_TextField
  locator: { css: '[data-test="username"]' }

Anmelden:
  class: okw_web_selenium.widgets.webse_button.WebSe_Button
  locator: { css: '[data-test="login-button"]' }
```

## Rules

| Wrong (technical) | Right (business) | Why |
|---|---|---|
| `txtName` | `Name` | Today a text field, tomorrow a multi-line field – the test stays the same |
| `btnOK` | `OK` | The test says "click OK", not "click button OK" |
| `cbStatus` | `Status` | If the ComboBox becomes a RadioList, no test changes |

Type prefixes (`txt`, `btn`, `cb`) are NOISE: the type is already
encoded in `class` and `locator`.

## Runnable Example

- Test: [SauceDemo_Login.robot](https://github.com/Hrabovszki1023/okw-examples/blob/master/selenium/saucedemo/tests/SauceDemo_Login.robot)
- YAML: [SauceDemoLogin.yaml](https://github.com/Hrabovszki1023/okw-examples/blob/master/selenium/saucedemo/locators/SauceDemoLogin.yaml)

## Related Patterns

- [Repeating Structure](wiederholende-struktur.md) – business names for elements that occur several times
- Basics: [YAML Locators](../grundlagen/yaml-locator.md), [GUI Objects](../grundlagen/gui-objekte.md)
