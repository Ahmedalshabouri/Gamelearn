# SwiftAssess – Signup Page (Katalon Project)

Functional automation for `https://app.swiftassess.com/Signup` using **Katalon Studio**.

Covers:
- Data‑driven signup (Name, Email, Account Name) with rotating CSV rows
- Negative case: existing email shows warning message
- Captcha refresh behavior (simple verification that the captcha changes on refresh)

> **Note on Captcha**: Production captcha can block unattended submission. For full end‑to‑end automation, use a **staging** URL with captcha bypass/disabled, or run tests that stop before submit.



---

## Prerequisites

- **Katalon Studio** (latest recommended)
- Chrome/Chromedriver (auto-managed by Katalon)
- Internet connectivity to the target URL
- (Optional) **Katalon Runtime Engine (KRE)** for CLI/CI runs

---

## Test Data

- `Data Files/signup data unique.csv` with headers: `Name, Email, Account Name`.
- The rotating pointer file is created automatically at runtime:  
  `Data Files/.row_pointer.txt` (1-based index, not committed to Git).

---

## How to Run (Katalon Studio UI)

1. Open Katalon Studio → **File > Open Project** → select this folder.
2. Confirm **Test Data** exists: `Data Files/signup data unique.csv`.
3. **Project > Settings > Report** → enabled **Take screenshot when execution failed** as required
4. Run **Test Suites > Signup**
5. Reports are generated under Reports

### Test Cases Included

- Signup happy flow
- Invalid scenario for existing email
- Try another word captcha test

---

## How to Run (Console/KRE)


---

## Reports & Screenshots

- **Functional suite reports:** `Reports/<Suite>/<timestamp>/` (HTML/JUnit/CSV depending on settings)
- **Screenshots on failure:** saved to the same **Report** folder by `ScreenshotsOnFailureListener.groovy`
- **Manual screenshots:** if you call `WebUI.takeScreenshot()` with no args, they’re saved under `<project>/Screenshots/`

---

## Known Constraints & Notes

- **Captcha** blocks unattended submit on production. Prefer staging with captcha bypass for E2E.
- The duplicate email negative test depends on reaching server-side validation (bypass captcha on staging).
- Locators may change over time; update Object Repository or in-code XPaths accordingly.

---

