---
name: Kinetic Overdrive
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#45474c'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#75777d'
  outline-variant: '#c5c6cd'
  surface-tint: '#545f73'
  primary: '#091426'
  on-primary: '#ffffff'
  primary-container: '#1e293b'
  on-primary-container: '#8590a6'
  inverse-primary: '#bcc7de'
  secondary: '#9d4300'
  on-secondary: '#ffffff'
  secondary-container: '#fd761a'
  on-secondary-container: '#5c2400'
  tertiary: '#041528'
  on-tertiary: '#ffffff'
  tertiary-container: '#1a2a3e'
  on-tertiary-container: '#8191a9'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e3fb'
  primary-fixed-dim: '#bcc7de'
  on-primary-fixed: '#111c2d'
  on-primary-fixed-variant: '#3c475a'
  secondary-fixed: '#ffdbca'
  secondary-fixed-dim: '#ffb690'
  on-secondary-fixed: '#341100'
  on-secondary-fixed-variant: '#783200'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  mono-data:
    fontFamily: monospace
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  container-max: 1440px
  gutter: 16px
---

## Brand & Style

The design system is engineered for the high-intensity environment of automotive service centers. It balances professional stability with high-visibility accents to ensure efficiency under pressure. The aesthetic is **Corporate Modern with Industrial accents**, prioritizing clarity, ruggedness, and rapid data processing. 

The target audience consists of service advisors and technicians who require high-contrast interfaces that remain legible in varied lighting conditions. The emotional response is one of **unfailing reliability and mechanical precision**. 

**Key Style Principles:**
- **Information Density:** High-density layouts that minimize scrolling and keep critical vehicle data "above the fold."
- **Functional Color:** Color is used sparingly but decisively to indicate status, urgency, and primary actions.
- **Structural Integrity:** Strong vertical and horizontal alignment reflecting the organized nature of a high-end workshop.

## Colors

The palette is anchored by **Deep Navy (#1e293b)**, providing a sense of authority and established trust. **Energetic Orange (#f97316)** serves as the "Ignition" color, used exclusively for primary calls to action, active states, and critical highlights.

**Color Logic:**
- **Surface Foundations:** Use `#f8fafc` for the main application background and pure white `#ffffff` for cards and interactive containers to create a subtle layered effect.
- **Typography:** Deep Navy is the primary text color for maximum legibility. Use the Tertiary Slate (#64748b) for secondary metadata and de-emphasized labels.
- **High-Visibility Accents:** The Orange accent should never be used for decorative elements; it is a functional signal for "Action Required."

## Typography

The design system utilizes **Inter** for its neutral, highly legible character and excellent performance in data-heavy tables. 

**Usage Guidelines:**
- **Display & Headlines:** Use Tight letter-spacing and Semi-Bold weights to mimic the look of automotive signage.
- **Labels:** Small caps or uppercase labels with increased letter spacing are used for table headers and form section titles to differentiate them from user data.
- **Data Display:** For VIN numbers, part IDs, and license plates, utilize a monospaced font stack to ensure every character is distinct and alignment remains perfect.
- **Mobile scaling:** On mobile devices, `display` typography should scale down to 28px to prevent excessive wrapping in repair order views.

## Layout & Spacing

The layout employs a **12-column fluid grid** with a fixed maximum width for desktop to maintain scan-lines in data tables. 

**Implementation Rules:**
- **Grid:** Use a 16px gutter on desktop and 12px on mobile. 
- **Sidebar:** A fixed 240px navigation sidebar on the left provides persistent access to "Work Orders," "Inventory," and "Customers."
- **Density:** In the "Workshop View," vertical padding is reduced to `sm` (8px) to maximize the number of visible rows. In "Customer Profile" views, padding increases to `md` (16px) for better readability.
- **Responsive Behavior:** On tablet, the sidebar collapses into an icon-only rail. On mobile, the layout shifts to a single-column stack with persistent "Quick Action" buttons at the bottom.

## Elevation & Depth

To maintain an industrial, focused feel, this design system avoids heavy shadows. Depth is communicated through **Tonal Layers and Low-Contrast Outlines**.

**Elevation Levels:**
- **Level 0 (Background):** `#f8fafc` - The canvas.
- **Level 1 (Cards/Tables):** White background with a 1px solid border of `#e2e8f0`. No shadow. This is the primary container for most workshop data.
- **Level 2 (Modals/Dropdowns):** White background with a subtle, tight shadow (0 4px 6px -1px rgb(0 0 0 / 0.1)) to separate temporary UI from the underlying work order.
- **Active State:** Elements being dragged or high-priority alerts use a slight "lift" effect using the secondary orange as a soft glow rather than a traditional shadow.

## Shapes

The design system uses a **Soft (4px)** corner radius. This choice reflects a balance between modern software aesthetics and the structural, "hard" edges found in automotive tools and machinery.

**Corner Rules:**
- **Standard:** 4px for buttons, input fields, and status badges.
- **Large:** 8px for main content cards and modal containers.
- **Pill:** Reserved exclusively for status indicators (e.g., "In Progress") to make them instantly distinguishable from interactive buttons.

## Components

### Buttons
- **Primary:** Solid Orange (#f97316) with White text. Bold, uppercase labels.
- **Secondary:** Deep Navy (#1e293b) outline with Deep Navy text.
- **Ghost:** No background or border, Slate (#64748b) text for low-priority actions.

### Data Tables
- **Header:** Slate background (#f1f5f9) with uppercase Deep Navy labels. 
- **Rows:** Alternating "zebra" stripes are not used; instead, use a 1px bottom border. Highlight the entire row on hover with a very light blue tint.

### Status Badges
- **Waiting:** Blue background with Deep Blue text.
- **In Progress:** Orange background with White text (high visibility).
- **Completed:** Green background with Dark Green text.
- **Formatting:** All caps, 10px bold text, 4px border radius.

### Stat Cards
- Large numeric value in Deep Navy.
- Small icon in the top right, tinted in a light version of the primary color.
- Trend indicator (e.g., "+12% vs last week") in 12px text.

### Input Fields
- 1px Slate border. On focus, the border changes to Deep Navy with a 2px Orange left-accent bar. This "mechanical focus" clearly indicates where the user is typing.

### Searchable Lists
- Used for vehicle lookup. Features a persistent search bar at the top with a magnifying glass icon. List items show "Vehicle Make/Model" as primary text and "License Plate" in monospaced secondary text.