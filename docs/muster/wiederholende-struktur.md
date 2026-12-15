---
source_hash: d93e7e558842
---

# Repeating Structure

| | |
|---|---|
| **Fights NOISE by** | DRY – Parameterisation |
| **Serves mindset** | [Signal vs. NOISE](../grundlagen/signal-vs-noise.md) |
| **Applies to** | Web Selenium, Java RemoteSwing (XPath locators) |

## Problem

Many user interfaces contain the same structure several times: product
cards, list entries, table rows. Without a pattern, every instance
needs its own YAML entry (`PreisBackpack`, `PreisBikeLight`, …) or an
index in the locator (`[3]`) that breaks as soon as the order changes.

## Solution

The structure is described **once** as a group with `__context__` and
a placeholder. The test selects the instance by a business value with
`SetContext`. After that, all keywords act only within this instance.

## Before / After

**Before** – one YAML entry per product:

```yaml
PreisBackpack:
  class: okw_web_selenium.widgets.webse_label.WebSe_Label
  locator: { xpath: '(//div[@data-test="inventory-item-price"])[1]' }
PreisBikeLight:
  class: okw_web_selenium.widgets.webse_label.WebSe_Label
  locator: { xpath: '(//div[@data-test="inventory-item-price"])[2]' }
# ... one entry per product
```

**After** – one definition for all products:

```yaml
ProduktKarte:
  __context__:
    locator: { xpath: '//div[@data-test="inventory-item"][.//div[@data-test="inventory-item-name" and text()="{ProduktName}"]]' }
  Produktpreis:
    class: okw_web_selenium.widgets.webse_label.WebSe_Label
    locator: { xpath: './/div[@data-test="inventory-item-price"]' }
```

```robot
SetContext     ProduktKarte    Sauce Labs Backpack
VerifyValue    Produktpreis    $29.99

SetContext     ProduktKarte    Sauce Labs Bike Light
VerifyValue    Produktpreis    $9.99
```

## Rules

- `__context__.locator` and the child locators must be **XPath**, the
  children **relative** (`.//...`).
- Placeholders in `{Name}` notation; several are possible.
- `SelectWindow` clears the context.

## Runnable Example

- Test: [SauceDemo_SetContext.robot](https://github.com/Hrabovszki1023/okw-examples/blob/master/selenium/saucedemo/tests/SauceDemo_SetContext.robot)
- YAML: [SauceDemoProducts.yaml](https://github.com/Hrabovszki1023/okw-examples/blob/master/selenium/saucedemo/locators/SauceDemoProducts.yaml)

## Related Patterns

- [Business Name Instead of Technical ID](fachname-statt-technik-id.md) – child elements carry business names too
- Basics: [SetContext](../grundlagen/setcontext.md)
- Web Selenium: [Repeating Structures](../gui/web-selenium/setcontext.md)
