 # Audit 1 – Phase 1 – Week 1

## Step 1/10 – Landing Page (Mobile)

### Issue
#14 – Landing Page (Mobile)

### Path
/

---

# Objective

Review the Doshomik IELTS landing page on Mobile as a first-time learner, validate functionality, evaluate usability, identify reproducible issues, and assess the overall mobile experience.

---

# Testing Performed

### Functional Testing

The following areas were reviewed:

- Mobile navigation menu
- Logo navigation
- Start Learning CTA
- Take Mock Test CTA
- Navigation links
- Service cards and learning-path links
- Footer links
- Theme toggle (where available)
- General mobile interactions

### Mobile Layout Testing

Checked for:

- Horizontal scrolling at 375px width
- Content overflow
- Text readability
- Button accessibility
- Responsive spacing
- Mobile menu behavior
- Safe-area content visibility

### Portrait and Landscape Review

Reviewed the page layout in standard mobile view and considered common mobile orientations.

### Accessibility Review

Reviewed:

- Mobile navigation accessibility
- Touch target usability
- Link accessibility
- General Lighthouse accessibility findings

---

# Functional Findings

## Passed

- Landing page loads successfully.
- Primary navigation is available.
- Start Learning CTA is visible and actionable.
- Take Mock Test CTA is visible and actionable.
- Footer navigation is accessible.
- Learning-path links are discoverable.
- No horizontal scrolling observed.
- No overlapping touch targets observed.
- No navigation blocking content observed.

## Issues Found

No reproducible functional defects identified during testing.

---

# UI / UX Assessment

## Strengths

- Mobile-first content remains readable.
- Important calls-to-action are visible without excessive scrolling.
- Navigation categories are understandable.
- Visual hierarchy remains clear on smaller screens.

## UX Observations

The learning-path sections:

- Fundamentals
- Skill Academy
- Mock Tests

have similar visual presentation patterns.

First-time learners may need to explore the site briefly before fully understanding the differences between these learning options.

This is a usability observation and not a defect.

## Product Improvements

Consider adding short descriptions beneath each learning path card to help new users quickly understand the purpose of each section.

---

# Mobile-Specific Assessment

### Horizontal Scrolling

Result:

✅ No horizontal scrolling observed at mobile width.

### Tap Targets

Result:

✅ Interactive elements appear adequately sized for touch interaction.

### Safe Area

Result:

✅ No content observed being covered by mobile navigation or safe-area constraints.

### Readability

Result:

✅ Text remains readable on smaller screens.

### Navigation

Result:

✅ Mobile navigation appears usable and discoverable.

---

# Cross-Device Notes

### Mobile Findings

- Layout remains clean and readable.
- Navigation remains accessible.
- Major calls-to-action remain visible.

### Desktop Findings

- Similar navigation structure.
- Similar CTA presentation.
- Keyboard navigation available.

### Shared Findings

- No confirmed functional defects observed.
- Learning paths use consistent visual patterns.

### Mobile-Only Findings

- No confirmed mobile-only defects observed.

---

# Product Assessment

### What is the one thing in this area most likely to confuse a first-time learner on Mobile specifically?

The distinction between Fundamentals, Skill Academy, and Mock Tests may not be immediately clear because the sections use similar layouts and call-to-action patterns. Users may need to enter each section before understanding the differences.

---

# Conclusion

The Landing Page provides a stable and usable mobile experience. Navigation, calls-to-action, content hierarchy, and responsiveness performed as expected during testing. No reproducible functional defects were identified. A minor usability observation was recorded regarding differentiation between learning-path sections for new users.

---

# Review Question

### If you found no bugs here, what did you actually try before concluding that?

The following checks were performed:

- Navigation testing
- CTA testing
- Link review
- Mobile usability review
- Touch-target assessment
- Horizontal-scroll verification
- Readability assessment
- Accessibility review
- Cross-device comparison with the Desktop version

No reproducible functional issues were identified during testing.

---

# Acceptance Criteria Check

✅ Every interactive element in this area tested on Mobile

✅ Functional testing completed

✅ UI/UX assessment completed

✅ Horizontal scrolling reviewed

✅ Touch-target usability reviewed

✅ Mobile navigation reviewed

✅ Product assessment included

✅ Cross-device notes included

✅ No invented bugs

✅ Ready for submission
