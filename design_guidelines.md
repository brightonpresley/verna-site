# Student Boarding House Finder - Design Guidelines

## Design Approach

**Reference-Based Approach:** Drawing inspiration from Airbnb's property showcasing patterns combined with Gen Alpha platforms (Discord, Figma) for glassmorphism and modern interaction patterns. Creating a premium, interactive experience that appeals to tech-savvy college students.

**Core Principles:**
- Glassmorphism-first design with layered depth
- Bold, confident typography
- Premium feel through subtle animations and polish
- Image-forward property showcasing
- Role-specific interface variations

## Typography

**Font Stack:**
- Primary: 'Inter' (Google Fonts) - Clean, modern sans-serif for UI
- Display: 'Space Grotesk' (Google Fonts) - Bold headings and hero text

**Hierarchy:**
- Hero Headlines: Space Grotesk, 56px/64px desktop, 36px/42px mobile, font-weight 700
- Section Headers: Space Grotesk, 36px/44px desktop, 28px/36px mobile, font-weight 600
- Card Titles: Inter, 24px/32px, font-weight 600
- Body Text: Inter, 16px/24px, font-weight 400
- Small Text/Labels: Inter, 14px/20px, font-weight 500
- Micro Text: Inter, 12px/18px, font-weight 400

## Layout System

**Spacing Primitives:** Use Tailwind units of 3, 4, 6, 8, 12, 16, 20, 24 (e.g., p-4, m-8, gap-6)

**Vertical Rhythm:**
- Section padding: py-16 mobile, py-24 desktop
- Card padding: p-6 standard, p-8 premium
- Component gaps: gap-6 standard, gap-8 generous

**Grid Systems:**
- Property Cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3, gap-6
- Features: grid-cols-1 md:grid-cols-3, gap-8
- Testimonials: grid-cols-1 md:grid-cols-2, gap-6

**Container Widths:**
- Full sections: w-full with inner max-w-7xl
- Content: max-w-6xl
- Forms: max-w-2xl

## Component Library

### Navigation
Glassmorphic header with backdrop-blur-xl, floating effect with subtle shadow. Logo left, navigation center, CTA buttons right. Sticky on scroll with enhanced blur.

### Hero Section (Landing)
Full-width with background gradient overlay, large hero image of modern student housing. Centered content with Space Grotesk display headline, search bar with glassmorphic treatment, CTA buttons with blurred backgrounds when over image.

### Property Cards
Glassmorphic cards with image-first layout. Property image fills top 60%, glass overlay on hover revealing quick stats. Bottom section contains title, location, price, key amenities. Subtle lift animation on hover.

### Search/Filter Panel
Glassmorphic sidebar or top bar with backdrop-blur-xl. Filter chips with glass treatment, range sliders with gradient fills, toggle switches with smooth animations.

### Profile Dashboards
Role-specific layouts:
- **Students:** Saved properties grid, tour schedule, application tracker
- **Owners:** Property management cards, booking calendar, analytics widgets
- **Agents:** Tour management table, lead pipeline, communication center

### Forms
Glass-contained with grouped fields. Input fields with subtle glass borders, focus states with orange glow. Upload areas with drag-drop states, progress indicators with gradient fills.

### Modals/Overlays
Full glassmorphic treatment with heavy backdrop-blur. Centered content with close button, smooth scale-in animation, edge glow effect.

### Buttons
- Primary: Gradient background (dark blue to lighter blue), white text, subtle hover lift
- Accent: Solid orange, white text, glow effect on hover
- Glass: Transparent with border, backdrop-blur, content-adaptive text
- On Images: Blurred background (backdrop-blur-md), border, no hover background changes

### Icons
Font Awesome (CDN) for UI icons. Size scale: text-base (16px), text-lg (20px), text-xl (24px), text-2xl (32px).

### Data Displays
Glass-contained stat cards with large numbers, labels below. Charts with gradient fills matching brand colors. Tables with alternating row backgrounds and glass header.

## Glassmorphism Implementation

**Standard Glass Treatment:**
- Background: Semi-transparent dark blue/gray (rgba)
- Backdrop filter: blur(12px) to blur(20px) depending on prominence
- Border: 1px solid white/10%
- Shadow: Subtle elevation shadows

**Layering:**
- Base layer: Subtle glass
- Elevated cards: Medium glass with stronger blur
- Modals/overlays: Heavy glass with maximum blur

## Images

**Hero Section:**
Large background image (1920x1080 minimum) showing modern student boarding house exterior/interior, warm lighting, inviting atmosphere. Image should convey premium, safe, community-focused living.

**Property Listings:**
Each property card requires primary image (800x600), showing best angle of property. Additional gallery images for detail views.

**Feature Sections:**
Lifestyle images showing students studying, socializing in common areas, modern amenities. Images should feel authentic, not overly staged (1200x800).

**Testimonials:**
Student profile photos (circular crop, 120x120), authentic headshots with natural backgrounds.

**About/Team (if applicable):**
Team photos, office spaces showing professionalism and approachability.

## Page-Specific Layouts

**Landing Page:**
Hero with search → Featured properties (3-column grid) → How it works (3-column with icons) → Stats/social proof (4-column) → Testimonials (2-column) → CTA section → Rich footer with newsletter

**Browse Properties:**
Filter sidebar (left, sticky) → Property grid (3-column) → Map view toggle option → Load more/pagination

**Property Detail:**
Full-width image gallery → Glass info panel (floating over images) → Description section → Amenities grid → Location map → Similar properties → Booking/contact CTA

**Dashboard (All Roles):**
Top stats bar (glass cards) → Role-specific content grid → Quick actions panel → Recent activity feed

## Animation Guidelines

**Sparingly Applied:**
- Card hover: Subtle lift (2-4px) with shadow increase
- Button interactions: Scale (0.98) on press
- Page transitions: Fade + slight slide (200ms)
- Modal entry: Scale from 0.95 to 1 (300ms)
- Loading states: Shimmer effect on glass surfaces

Avoid excessive parallax, scroll-triggered animations, or continuous motion.