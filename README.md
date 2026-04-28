![Accessibility](https://img.shields.io/badge/Accessibility-WCAG%202.1%20AA-blue)
![Audit Type](https://img.shields.io/badge/Audit-Manual%20%2B%20Automated-orange)
![Tools](https://img.shields.io/badge/Tools-Axe%20%7C%20WAVE%20%7C%20NVDA-green)
![Axe DevTools](https://img.shields.io/badge/Axe%20DevTools-Accessibility-blue)
![WAVE](https://img.shields.io/badge/WAVE-Accessibility-purple)
![Lighthouse](https://img.shields.io/badge/Google%20Lighthouse-Audit-orange)
![NVDA](https://img.shields.io/badge/NVDA-Screen%20Reader-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Score](https://img.shields.io/badge/Score-30.5%25-red)

# Accessibility Audit – Aguas Corrientes Website

This repository contains a real-world accessibility audit performed on a public website using both automated tools and manual testing techniques.

## 📌 Overview

The goal of this project is to evaluate the accessibility compliance of a web application based on **WCAG 2.1 / 2.2 (AA)** standards, identifying issues that may impact users with disabilities and proposing improvements.

## 🧪 Tools Used

- Axe DevTools (Chrome)
- WAVE Evaluation Tool
- NVDA Screen Reader
- Manual keyboard navigation

## 📊 Key Metrics

| Metric | Value |
|------|------|
| Total Issues Detected | 44 |
| Accessibility Health Score | 30.5% |
| WCAG Compliance Level | WCAG 2.1 / 2.2 AA |
| WAVE IAM Score | 2 / 10 |

## 🚨 Summary of Findings

The application shows a **low accessibility score (30%)**, mainly affected by:

- Critical navigation issues
- Poor color contrast (WCAG AA violations)
- Missing labels and ARIA issues
- Structural and semantic HTML problems

## ❗ Issues Identified

### 🔴 Critical Issues

- ARIA role misuse in navigation (`tablist` without proper child roles)

### 🟠 Serious Issues

- Links without discernible text (e.g., social media icons, footer links)

### 🟡 Moderate Issues

- Missing labels in 9 form fields
- Missing accessible text in "Submit" button
- Broken ARIA references in navigation dropdown
- Missing `alt` text in images
- Incorrect label association in "Remember me" checkbox
- Missing `<h1>` element
- Skipped heading levels (e.g., `<h1>` → `<h3>`)
- Missing `<main>` landmark
- Social media icons using `title` instead of `alt`

### 🔵 Minor Issues

- Redundant `title` attributes (duplicate of visible text)
- Non-descriptive ARIA labels
- Static ARIA states (`aria-expanded` not updating)

## 🧠 Manual Testing

Manual accessibility validation was performed using keyboard navigation and NVDA screen reader.

### ✅ Results

- Interactive controls are keyboard focusable: **Pass**
- Interactive elements indicate purpose and state: **Pass**
- Logical tab order: **Pass**
- Visual order follows DOM order: **Pass**
- No focus traps: **Pass**
- Custom controls have associated labels: **Pass**


## 📷 Screenshots

<img width="885" height="415" alt="NVDA" src="https://github.com/user-attachments/assets/14e77e99-6d26-416a-bece-e2c0a032e7b7" />
<img width="885" height="371" alt="light house testing" src="https://github.com/user-attachments/assets/46ef74dd-6ba6-40bd-ac22-f1cb5fd25a69" />
<img width="1770" height="829" alt="Captura de pantalla 2026-04-28 185747" src="https://github.com/user-attachments/assets/c8ca7a98-18cd-438d-959a-c1bac2c45c8b" />
<img width="1894" height="937" alt="Captura de pantalla 2026-04-24 120822" src="https://github.com/user-attachments/assets/f9860653-b1ce-44d4-b750-bb20efd7385e" />


## 🎯 Conclusion

This audit highlights common accessibility issues found in real-world applications, particularly around:

- Semantic HTML structure
- ARIA implementation
- Form accessibility
- Navigation and screen reader support

Improving these areas would significantly enhance usability for users relying on assistive technologies.

---

## 👨‍💻 Author

QA Engineer focused on Automation & Accessibility Testing.
