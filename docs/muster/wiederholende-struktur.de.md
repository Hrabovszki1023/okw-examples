# Wiederholende Struktur

| | |
|---|---|
| **NOISE-Bekämpfung durch** | DRY – Parametrisierung |
| **Dient der Denkweise** | [Signal vs. NOISE](../grundlagen/signal-vs-noise.md) |
| **Gilt für** | Web Selenium, Java RemoteSwing (XPath-Locatoren) |

## Problem

Viele Oberflächen enthalten dieselbe Struktur mehrfach: Produktkarten,
Listeneinträge, Tabellenzeilen. Ohne Muster bräuchte jede Instanz einen
eigenen YAML-Eintrag (`PreisBackpack`, `PreisBikeLight`, …) oder einen
Index im Locator (`[3]`), der bricht, sobald sich die Reihenfolge ändert.

## Lösung

Die Struktur wird **einmal** als Gruppe mit `__context__` und einem
Platzhalter beschrieben. Der Test wählt die Instanz über einen
fachlichen Wert mit `SetContext`. Danach wirken alle Keywords nur
innerhalb dieser Instanz.

## Vorher / Nachher

**Vorher** – ein YAML-Eintrag pro Produkt:

```yaml
PreisBackpack:
  class: okw_web_selenium.widgets.webse_label.WebSe_Label
  locator: { xpath: '(//div[@data-test="inventory-item-price"])[1]' }
PreisBikeLight:
  class: okw_web_selenium.widgets.webse_label.WebSe_Label
  locator: { xpath: '(//div[@data-test="inventory-item-price"])[2]' }
# ... ein Eintrag pro Produkt
```

**Nachher** – eine Definition für alle Produkte:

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

## Regeln

- `__context__.locator` und die Kind-Locatoren müssen **XPath** sein,
  die Kinder **relativ** (`.//...`).
- Platzhalter in `{Name}`-Schreibweise; mehrere sind möglich.
- `SelectWindow` löscht den Kontext.

## Lauffähiges Beispiel

- Test: [SauceDemo_SetContext.robot](https://github.com/Hrabovszki1023/okw-examples/blob/master/selenium/saucedemo/tests/SauceDemo_SetContext.robot)
- YAML: [SauceDemoProducts.yaml](https://github.com/Hrabovszki1023/okw-examples/blob/master/selenium/saucedemo/locators/SauceDemoProducts.yaml)

## Verwandte Muster

- [Fachname statt Technik-ID](fachname-statt-technik-id.md) – auch Kind-Elemente tragen Fachnamen
- Grundlagen: [SetContext](../grundlagen/setcontext.md)
- Web Selenium: [Wiederholende Strukturen](../gui/web-selenium/setcontext.md)
