# Design Guidelines: Pediatric Hospital Management System

## Design Approach

**Selected Approach:** Design System (Material Design principles)
**Rationale:** Medical dashboard requiring clarity, trust, and efficient information display. Material Design's structured approach with clear data hierarchy suits healthcare contexts.

## Design Principles
1. **Clinical Clarity:** Information must be instantly scannable and unambiguous
2. **Gentle Professionalism:** Pediatric-appropriate warmth without compromising medical credibility
3. **Status-First Design:** Patient conditions and bed availability must be immediately visible

## Typography

**Font Family:** Inter (primary), Roboto (fallback) via Google Fonts CDN

**Hierarchy:**
- Dashboard Title: text-3xl font-bold
- Section Headers: text-2xl font-semibold
- Department Names: text-xl font-semibold
- Patient Names: text-base font-medium
- Status/Metadata: text-sm font-normal
- Small Labels: text-xs font-medium uppercase tracking-wide

## Layout System

**Spacing Units:** Tailwind units of 3, 4, 6, and 8
- Card padding: p-6
- Section spacing: space-y-6
- Grid gaps: gap-4 or gap-6
- Component margins: mb-4, mt-8

**Container Strategy:**
- Dashboard: max-w-7xl mx-auto px-4
- Department grids: grid-cols-1 md:grid-cols-2 lg:grid-cols-4
- Patient lists: grid-cols-1 lg:grid-cols-2

## Core Components

**Department Cards:**
- Rounded corners (rounded-lg)
- Subtle shadow (shadow-md)
- Header with department name and icon (Heroicons medical icons)
- Key metrics display: Total Beds | Occupied | Available
- Visual bed occupancy indicator (progress bar or fraction display)
- Quick action button "View Details"

**Patient Information Cards:**
- Compact horizontal layout on desktop, vertical on mobile
- Patient photo placeholder (circular, w-12 h-12)
- Name, age, patient ID in primary section
- Admission date and duration in secondary text
- Condition status badge (rounded-full, px-3 py-1)
- Assigned bed number clearly displayed

**Status Badges:**
- Stable, Critical, Monitoring, Recovering states
- Pill-shaped badges with icons
- Positioned consistently top-right on patient cards

**Navigation:**
- Horizontal tab navigation for departments
- Clean sidebar for main sections (Dashboard, Patients, Reports)
- Hospital logo and name in header

**Data Tables (if needed):**
- Clean borders, alternating row backgrounds
- Sortable column headers
- Fixed header on scroll
- Responsive: cards on mobile, table on desktop

## Bed Occupancy Visualization

- Horizontal progress bars showing occupancy percentage
- Numerical display: "18/24 Beds Occupied"
- Visual bed grid (optional): Small squares representing each bed (filled/empty states)

## Icons

**Library:** Heroicons (via CDN)
**Usage:**
- Medical cross for departments
- Baby icon for nursery
- User icons for patients
- Bed icons for occupancy
- Status indicators (checkmark, alert)

## Images

**Hero Section:** No large hero image
**Department Icons:** Use Heroicons medical/pediatric themed icons
**Patient Placeholders:** Avatar placeholder circles (generate via placeholder service or initials)
**Optional Visual Touch:** Small decorative medical illustration in dashboard header corner

## Animations

**Minimal Interactions:**
- Card hover: subtle scale (scale-105) and shadow increase
- Button hover: slight opacity change
- Page transitions: simple fade-in
**No:** Complex scroll animations, loading spinners beyond basic states

## Accessibility

- ARIA labels on all status badges and icons
- Keyboard navigation for all interactive elements
- High contrast text for medical data
- Screen reader friendly table structures
- Focus states clearly visible (ring-2)

## Page Structure

**Dashboard:**
1. Header with hospital name and navigation
2. Overview metrics row (4 cards for 4 departments)
3. Department quick-view grid showing current status
4. Recent admissions list (last 5-10 patients across departments)

**Department Detail Pages:**
1. Department header with full statistics
2. Bed occupancy detailed view
3. Current patients list with full details
4. Filter/search functionality

**Responsive Behavior:**
- Mobile: Single column, stacked cards
- Tablet: 2-column grid
- Desktop: 4-column dashboard, 2-3 column detail views