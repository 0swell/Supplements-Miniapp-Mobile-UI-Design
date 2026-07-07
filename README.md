# Supplements Mobile UI Design

📅 **Başlangıç:** 17.05.2026 • **Bitiş:** 16.06.2026

Mobile UI/UX Design — Design System, Auto Layout & Component-based Figma Project

## About

A mobile UI design project for a **supplement subscription app**, built entirely in Figma. The project includes a complete design system, three app screens, and a fully component-based architecture using Auto Layout, Components, and Variants.

**Platform:** iPhone 14-15 Pro Max (430 × 932)  
**Font:** Fira Sans  
**Grid:** 4 columns · 24px gutter · 24px margin  
**Color Palette:** [Wada Sanzo Colors — Combination #141](https://www.wada-sanzo-colors.com/combination/classic/141)

## Design System

A systematic design system was built before the screens, covering colors, typography, components, and grid specifications.

<p align="center">
  <img src="design-system/design-system.png" alt="Design System" />
</p>

### Colors

Color palette inspired by **Sanzo Wada's Combination #141**, following the **60-30-10 rule**:

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| Primary | 🔵 | `#12354E` | Backgrounds, headers, frames (60%) |
| Secondary | 🟠 | `#F37420` | Buttons, interactive elements (30%) |
| Tertiary | 🟢 | `#AFD472` | Accent, health/nature theme (10%) |

6 shade tones of the primary color were generated (Lighter → Dark) with **WCAG AAA** contrast compliance.

### Typography

| Style | Size | Usage |
|-------|------|-------|
| H1 | 28pt Bold | Page titles |
| H2 | 20pt | Section headers |
| H3 | 16pt | Card titles |
| Body | 16pt | General content |
| Button | 16/14/12pt | Button labels |
| Label | 14pt | Helper text |

### Components & Variants

**Components built:**
- **Buttons** — Small, Medium, Large (with/without icon variants)
- **Inputs** — Email and Password fields with icons
- **Product Cards** — 4 product types × multiple size variants
- **Navigation** — Nav Bar, Status Bar, Icon set, Logo

**Variants used:**
- Buttons: Normal → Hover → Pressing states
- Cards: Normal → Hover states

### Auto Layout

Auto Layout is applied to nearly all component internals for flexible, scalable design.

<p align="center">
  <img src="design-system/auto-layout-example.png" width="600" alt="Auto Layout Example - Button Component" />
</p>

- **Buttons:** Horizontal AL, Hug × 48px, 24/14px padding, 10px gap
- **Inputs:** Horizontal AL for icon + placeholder + accessory alignment
- **Cards:** AL for image, text, price, and button arrangement
- **Page Frames:** Vertical AL on Login and Home main frames

## Screens

The app flow consists of three screens: Login → Home → Detail.

<p align="center">
  <img src="screens/login-screen.jpg" width="230" alt="Login Screen" />
  &nbsp;&nbsp;
  <img src="screens/home-page.jpg" width="230" alt="Home Page" />
  &nbsp;&nbsp;
  <img src="screens/detail-page.jpg" width="230" alt="Detail Page" />
</p>

### Login Screen
User entry point with email/password inputs and a Login button. Features the app logo and a diagonal stripe brand pattern.

### Home Page
Product listing with four supplement packages (Economic Box, Balanced Box, Intensive Routine, Luxurious Blend) displayed as interactive cards with product images, ingredients, pricing, and purchase buttons.

### Detail Page
Expanded view of a selected product showing a large product image, full ingredient list, product description, and purchase action.

## Figma

🔗 [MobileDesignProject — Figma](https://www.figma.com/design/tHInl03N2hld011O7q9twJ/MobileDesignProject?node-id=0-1&t=QpFGJbO9DGVA0Fga-1)

## Tech Stack

- **Design Tool:** Figma
- **Plugins Used:** Unsplash, Pexels, Iconify, Foundation (Color Generation), Fast Isometric
- **Color Reference:** [Wada Sanzo Colors — Combination #141](https://www.wada-sanzo-colors.com/combination/classic/141)

---

*Built as part of TNC Group — UI/UX & Web Design Internship Program*
