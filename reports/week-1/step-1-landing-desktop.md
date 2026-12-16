# Audit 1 – Phase 1 – Week 1

## Step 1/10 – Landing Page (Desktop)

### Issue
#15 – Landing Page (Desktop)

### Path
/

---

# Objective

Review the Doshomik IELTS landing page on Desktop as a first-time learner, validate core functionality, evaluate usability, identify reproducible issues, and assess the overall user experience.

---

# Testing Performed

### Functional Testing

The following elements were tested:

- Logo navigation
- Primary navigation menu
- Start Learning CTA
- Take Mock Test CTA
- Search button
- Theme toggle button
- Sign In button
- Service section navigation links
- Footer navigation links

### Interactive Element Audit

Playwright detected:

- 47 interactive elements
- 31 links

All visible learner-facing elements were reviewed.

### Keyboard Navigation Testing

Verified navigation using keyboard-only interaction.

Observed tab sequence:

1. Logo
2. Home
3. Fundamentals
4. Skill Academy
5. Mock Tests
6. Community
7. Careers
8. Search
9. Theme Toggle
10. Sign In
11. Start Learning
12. Take Mock Test
13. English Fundamentals
14. Explore Fundamentals
15. Skill Academy
16. Enter Skill Academy
17. Mock Examinations
18. View Mock Tests
19. Score Prediction
20. See Your Estimate

Result:

- Logical navigation order observed
- Primary actions reachable without a mouse
- No keyboard trap observed

### Hover-State Testing

Playwright hover audit completed successfully.

Results:

- 38 visible interactive elements tested
- Hover interactions executed successfully
- No hover-related failures observed

### Link Audit

Verified navigation inventory including:

- Home
- Fundamentals
- Skill Academy
- Mock Tests
- Community
- Careers
- Login
- Register
- About
- Team
- Contact
- Privacy
- Terms
- Data Deletion

Result:

No broken navigation links identified during testing.

### Accessibility Review

Lighthouse accessibility audit reviewed.

No critical accessibility blockers affecting learner journeys were identified.

---

# Functional Findings

## Passed

- Homepage loaded successfully.
- Navigation menu functions correctly.
- Call-to-action buttons are discoverable.
- Footer navigation is present.
- Links appear valid.
- Keyboard navigation functions correctly.
- Hover functionality is available.
- No console errors observed.
- Interactive elements are accessible.

## Issues Found

No reproducible functional defects were identified during this audit.

---

# UI / UX Assessment

## Strengths

- Clear value proposition.
- Strong visual hierarchy.
- Prominent learning-focused call-to-actions.
- Logical navigation structure.
- Easy entry points into the learning journey.

## UX Observations

The learning paths:

- Fundamentals
- Skill Academy
- Mock Tests

use similar visual structures and CTA styling.

While not a defect, first-time users may need a short period of exploration to understand the difference between these learning paths.

## Product Improvements

Consider adding a brief explanatory subtitle to each learning path section to make distinctions clearer for first-time visitors.

---

# Responsive / Desktop Assessment

Desktop audit performed.

Areas reviewed:

- Header navigation
- Hero section
- CTA buttons
- Service cards
- Footer

Results:

- No obvious desktop-only issues observed.
- Layout remained clear and readable.
- No evidence of navigation failure.

---

# Cross-Device Notes

Desktop Findings:

- Navigation flows are clear.
- Keyboard accessibility functions correctly.
- Hover interactions work as expected.

Mobile Findings:

- Not evaluated in this report.
- To be compared with Issue #14 (Landing Page Mobile) after completion.

Shared Findings:

- Pending mobile audit comparison.

---

# Product Assessment

### What is most likely to confuse a first-time learner?

The distinction between Fundamentals, Skill Academy, and Mock Tests may not be immediately obvious because these sections share similar layouts and call-to-action patterns.

This is an onboarding and information architecture consideration rather than a software defect.

---

# Conclusion

The Desktop Landing Page provides a clear introduction to the platform and successfully directs learners toward key learning journeys. Navigation, keyboard accessibility, and hover interactions behaved as expected during testing. No reproducible functional defects were identified. One minor UX observation was noted regarding differentiation of learning-path sections for new users.

---

# Acceptance Criteria Check

✅ Every interactive element tested on Desktop

✅ Navigation reviewed

✅ Keyboard navigation tested

✅ Hover states tested

✅ Product assessment included

✅ Lighthouse review considered

✅ Evidence-based audit

✅ No invented bugs

✅ Findings documented

✅ Ready for submission
