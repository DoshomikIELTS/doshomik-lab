# Audit 1: Phase 1, Week 1
## Step 3/10: Login & Password Recovery (Desktop)

**Issue:** #19  
**Website:** https://doshomikielts.com  
**Paths:** `/login`, `/forgot-password`, `/reset-password`  
**Testing Tool:** Playwright  
**Viewport:** Desktop  
**Resolutions:** 1280 × 800px, 1440 × 900px, 1920 × 1080px

---

## 1. Objective

Evaluate the Login & Password Recovery experience on desktop devices from a learner's perspective.

The audit focuses on authentication functionality, navigation, responsiveness, keyboard accessibility, hover interactions, and potential usability problems.

---

## 2. Testing Performed

Twelve automated Playwright tests were successfully executed.

### Login Page

- Login page loaded successfully.
- Initial inspection detected 22 interactive elements.
- Page heading: "Welcome back".
- Google authentication button identified.
- Passwordless email sign-in option identified.
- Facebook and X authentication options were marked "COMING SOON".
- No conventional password input was present after the login interface rendered.

**Result:** Login interface inspected successfully.

### Authentication Methods

The login page provides:

- Sign in with Google.
- Email a sign-in link.
- Facebook (Coming Soon).
- X (Coming Soon).

The email sign-in interface includes:

- Email input field.
- Email me a sign-in link button.

Successful authentication and email-link delivery were not verified.

**Result:** Available authentication methods identified.

### Password Recovery

Direct navigation to `/forgot-password` and `/reset-password` resulted in:

- Redirect to `/login`.
- Login page displayed after navigation.
- No separate password-recovery form was observed.

This behavior may be intentional because the website uses passwordless authentication.

**Result:** Redirect observed. No confirmed bug.

### Desktop Responsiveness

**1280 × 800px**

- Viewport width: 1280px.
- Document width: 1280px.
- Horizontal overflow: None.

**1440 × 900px**

- Viewport width: 1440px.
- Document width: 1440px.
- Horizontal overflow: None.

**1920 × 1080px**

- Viewport width: 1920px.
- Document width: 1920px.
- Horizontal overflow: None.

Additional browser resizing checks were performed at:

- 900px
- 1100px
- 1280px
- 1440px
- 1600px
- 1920px

No horizontal overflow was detected at any tested width.

**Result:** No horizontal overflow detected.

### Keyboard Navigation

- 50 Tab presses were recorded.
- Keyboard focus information was collected.
- Results were saved as JSON evidence.

**Result:** Keyboard navigation exercised. Logical Tab order and visible focus indicators require further verification.

### Hover States

- 19 interactive controls were inspected.
- Hover-state information was recorded.

**Result:** Hover testing executed. Meaningful visual feedback requires further review.

### Console Errors

- JavaScript console errors detected: 0.
- Page errors detected: 0.

**Result:** No console or page errors observed.

---

## 3. UI/UX Assessment

### Strengths

- Login page loads successfully.
- Google and email-link authentication methods are available.
- Unavailable social authentication options are clearly marked.
- Passwordless email sign-in provides an alternative to conventional password-based login.
- No horizontal overflow was detected across tested desktop widths.

### UX Observation 1: Passwordless Authentication

The login page provides Google authentication and email sign-in links instead of a conventional email/password form.

Learners expecting traditional password-based login may initially search for a password field that is not present.

**Classification:** UX observation, not a functional bug.

### UX Observation 2: Password Recovery Navigation

Direct access to `/forgot-password` and `/reset-password` redirects users to `/login`.

Because the login interface uses passwordless authentication, these redirects may be expected behavior.

**Classification:** Expected-behavior observation requiring confirmation.

### UX Observation 3: Login Interface Rendering

During initial automated inspection, only navigation and footer elements were detected.

A subsequent rendering test confirmed that the login interface appeared after the initial page content.

This explains why the earlier tests did not detect authentication controls.

**Classification:** Test-timing observation, not a confirmed functional defect.

---

## 4. Functional Findings

### Passed Checks

- Login page availability.
- Interactive-element discovery.
- Authentication-method identification.
- Login interface rendering investigation.
- Password-recovery route inspection.
- Horizontal overflow testing at 1280px.
- Horizontal overflow testing at 1440px.
- Horizontal overflow testing at 1920px.
- Browser resizing checks.
- Keyboard navigation recording.
- Hover-state inspection.
- Console error monitoring.

### Findings Requiring Further Verification

- Successful Google authentication.
- Email sign-in link submission and delivery.
- Invalid email validation.
- Authentication error handling.
- Visible keyboard focus indicators.
- Logical keyboard navigation order.
- Hover-state feedback consistency.
- Visual layout and spacing.
- Comparison with Mobile Issue #18.

---

## 5. Bugs Found

**No confirmed reproducible functional bugs were identified from the automated evidence.**

The password-recovery redirects and delayed login-interface rendering were investigated but were not established as defects.

No bug report was created.

---

## 6. Product Improvements

### Improvement 1: Clearer Authentication Instructions

Consider including a short explanation that learners can sign in using Google or an email sign-in link without a password.

This could help first-time learners understand the available authentication methods.

### Improvement 2: Password Recovery Guidance

Consider displaying clear instructions when learners access password-recovery URLs.

This could reduce confusion about the available sign-in methods.

---

## 7. Cross-Device Notes

### Desktop

- Login interface loads successfully after initial page content.
- Google and passwordless email authentication methods identified.
- No horizontal overflow at tested desktop widths.
- No console errors detected.
- Direct password-recovery navigation redirects to login.

### Mobile

Corresponding issue: #18.

No mobile comparison results were supplied for this report.

**Confirmed desktop-only bugs:** None.

---

## 8. Review Questions

### Q1. What is most likely to confuse a first-time learner on Desktop?

The passwordless authentication approach may initially be unfamiliar to learners expecting a conventional email/password form.

The website instead provides Google authentication and email sign-in links.

A brief explanation of these methods could improve clarity.

### Q2. If no bugs were found, what was tested?

Twelve automated Playwright tests were executed, covering:

1. Login page inspection.
2. Interactive-element inventory.
3. Login form investigation.
4. Forgot-password navigation.
5. Reset-password navigation.
6. Desktop responsive layout.
7. Keyboard navigation.
8. Hover-state inspection.
9. Browser resizing.
10. Console and accessibility inspection.
11. Login method investigation.
12. Login content rendering.

All twelve tests executed successfully.

No reproducible functional defect was confirmed from these checks.

---

## 9. Evidence

**Evidence Folder:** `evidence/step-03-login-desktop/`

### Screenshot Evidence

- `01-login-page.png`
- `03-login-validation.png`
- `04-forgot-password.png`
- `05-reset-password.png`
- `06-desktop-1280.png`
- `06-desktop-1440.png`
- `06-desktop-1920.png`
- `11-login-method.png`
- `12-login-rendering.png`

### JSON Evidence

- `01-login-inspection.json`
- `02-interactive-elements.json`
- `03-login-validation.json`
- `04-forgot-password.json`
- `05-reset-password.json`
- `06-desktop-responsive.json`
- `07-keyboard-navigation.json`
- `08-hover-states.json`
- `09-browser-resize.json`
- `10-console-accessibility.json`
- `11-login-method.json`
- `12-login-rendering.json`

### Automated Test Summary

- Tests executed: 12
- Tests passed: 12
- Tests failed: 0

---

## 10. Conclusion

The Login & Password Recovery desktop audit successfully examined the authentication interface, available sign-in methods, password-recovery navigation, responsive layout, keyboard navigation, hover interactions, and login-interface rendering.

No horizontal overflow was detected at the tested desktop resolutions or during additional browser resizing checks.

Google authentication and passwordless email sign-in were identified as the available authentication methods, while Facebook and X were marked as coming soon.

No JavaScript console or page errors were recorded.

**No reproducible functional defects were confirmed from the available automated evidence.**

Successful authentication, email-link delivery, keyboard focus visibility, hover feedback, and mobile comparison remain unverified, so the audit is partially complete.
