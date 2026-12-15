# Fachname statt Technik-ID

| | |
|---|---|
| **NOISE-Bekämpfung durch** | DRY – Referenz |
| **Dient der Denkweise** | [Signal vs. NOISE](../grundlagen/signal-vs-noise.md) |
| **Gilt für** | alle GUI-Bibliotheken (Web Selenium, Java RemoteSwing, SAP GUI) |

## Problem

Technische IDs und Locatoren stehen direkt im Testfall. Sie
wiederholen sich in jedem Test, der dasselbe GUI-Objekt nutzt. Ändert
sich die ID, muss man jeden dieser Tests anpassen. Der Leser sieht
außerdem Technik statt Fachlichkeit: `data-test="login-button"` sagt
weniger als `Anmelden`.

## Lösung

Der Test verwendet nur den **fachlichen Namen**. Der technische Wert
steht an **genau einer** Stelle, in der YAML-Locator-Datei. Der
fachliche Name wird x-fach verwendet und zeigt auf genau einen
konkreten Wert.

## Vorher / Nachher

**Vorher** – Technik im Test, in jedem Test wiederholt:

```robot
Input Text       css:[data-test="username"]    standard_user
Input Text       css:[data-test="password"]    secret_sauce
Click Button     css:[data-test="login-button"]
```

**Nachher** – nur Fachnamen im Test:

```robot
SelectWindow    SauceDemoLogin
SetValue        Benutzer    standard_user
SetValue        Passwort    secret_sauce
ClickOn         Anmelden
```

Der technische Wert steht einmal in der YAML-Datei:

```yaml
Benutzer:
  class: okw_web_selenium.widgets.webse_textfield.WebSe_TextField
  locator: { css: '[data-test="username"]' }

Anmelden:
  class: okw_web_selenium.widgets.webse_button.WebSe_Button
  locator: { css: '[data-test="login-button"]' }
```

## Regeln

| Falsch (technisch) | Richtig (fachlich) | Warum |
|---|---|---|
| `txtName` | `Name` | Heute ein Textfeld, morgen ein mehrzeiliges Feld – der Test bleibt gleich |
| `btnOK` | `OK` | Der Test sagt „klicke OK“, nicht „klicke Button OK“ |
| `cbStatus` | `Status` | Wird aus der ComboBox eine RadioList, ändert sich kein Test |

Typ-Präfixe (`txt`, `btn`, `cb`) sind NOISE: Der Typ steht bereits in
`class` und `locator`.

## Lauffähiges Beispiel

- Test: [SauceDemo_Login.robot](https://github.com/Hrabovszki1023/okw-examples/blob/master/selenium/saucedemo/tests/SauceDemo_Login.robot)
- YAML: [SauceDemoLogin.yaml](https://github.com/Hrabovszki1023/okw-examples/blob/master/selenium/saucedemo/locators/SauceDemoLogin.yaml)

## Verwandte Muster

- [Wiederholende Struktur](wiederholende-struktur.md) – Fachnamen für Elemente, die mehrfach vorkommen
- Grundlagen: [YAML-Locator](../grundlagen/yaml-locator.md), [GUI-Objekte](../grundlagen/gui-objekte.md)
