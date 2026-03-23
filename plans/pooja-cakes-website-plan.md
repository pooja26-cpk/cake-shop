# Pooja Cakes Website - Project Plan

## Project Overview
- **Project Name:** Pooja Cakes Website
- **Type:** Single-page business website
- **Core Functionality:** A modern, responsive cake shop website to showcase services, gallery, and contact information
- **Target Users:** Potential customers looking for cakes for birthdays, weddings, and custom orders

---

## Design System

### Color Palette
| Color | Hex Code | Usage |
|-------|----------|-------|
| Primary Pink | #FF6B9D | Buttons, accents, highlights |
| Soft Pink | #FFE4EC | Backgrounds, cards |
| Light Pink | #FFF0F5 | Section backgrounds |
| White | #FFFFFF | Card backgrounds, text on dark |
| Dark Text | #2D2D2D | Primary text |
| Secondary Text | #666666 | Subtitles, descriptions |
| Accent Gold | #D4AF37 | Premium accents, icons |
| Pastel Yellow | #FFF5E6 | Alternate section background |

### Typography
- **Primary Font:** "Playfair Display" (headings) - elegant, premium feel
- **Secondary Font:** "Poppins" (body text) - clean, modern readability
- **Font Sizes:**
  - Hero Title: 3.5rem (desktop), 2.5rem (mobile)
  - Section Titles: 2.5rem (desktop), 1.8rem (mobile)
  - Body Text: 1rem
  - Small Text: 0.875rem

### Spacing System
- Section Padding: 80px vertical (desktop), 50px (mobile)
- Card Padding: 30px
- Element Margins: 20px standard gap

---

## Page Structure

### 1. Navigation Bar (Sticky)
- Logo: "Pooja Cakes" with cake icon
- Menu Links: Home, About, Services, Gallery, Contact
- Mobile: Hamburger menu with slide-in navigation
- Background: White with subtle shadow on scroll

### 2. Home/Hero Section
- Full-width hero banner with background image
- Overlay gradient for text readability
- Content:
  - Title: "Delicious Cakes for Every Occasion"
  - Subtitle: "Freshly baked with love"
  - CTA Button: "Order Now" (pink with hover animation)
- Scroll indicator animation

### 3. About Section
- Two-column layout (image + text)
- Content:
  - Shop description emphasizing quality, freshness, custom designs
  - Key highlights with icons
- Decorative elements

### 4. Services Section
- 3 service cards in row (stacked on mobile)
- Services:
  1. Birthday Cakes - Fun, colorful designs
  2. Wedding Cakes - Elegant, premium designs
  3. Custom Cakes - Personalized creations
- Each card: Icon, title, description, hover effect

### 5. Gallery Section
- 4-6 cake images in responsive grid
- Masonry-style or uniform grid
- Hover effect: Zoom + overlay with "View" text
- Lightbox functionality on click

### 6. Contact Section
- Two-column layout: Form + Contact Info
- Form Fields:
  - Name (text input)
  - Email (email input)
  - Message (textarea)
- Submit Button
- Contact Info:
  - Phone: +91-XXXXXXXXXX (placeholder)
  - WhatsApp button (green, prominent)
  - Address placeholder

### 7. Footer
- Logo and brief description
- Quick links
- Social media icons
- Copyright text

---

## Functionality Specification

### Navigation
- Sticky navbar with background change on scroll
- Smooth scroll to sections on click
- Mobile hamburger menu toggle
- Active state for current section

### Animations
- Hero: Fade-in on load, subtle floating animation
- Sections: Fade-in on scroll (intersection observer)
- Buttons: Scale + shadow on hover
- Cards: Lift + shadow on hover
- Gallery: Zoom on hover

### Form Handling
- Client-side validation
- Success/error message display
- WhatsApp pre-filled message integration

### Responsive Breakpoints
- Desktop: > 1024px
- Tablet: 768px - 1024px
- Mobile: < 768px

---

## File Structure
```
pooja-cakes/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # All styles
├── js/
│   └── main.js         # JavaScript functionality
└── images/             # Image assets (placeholder URLs)
```

---

## Implementation Steps

### Step 1: HTML Structure
- [ ] Create index.html with all sections
- [ ] Add semantic HTML5 elements
- [ ] Include Google Fonts
- [ ] Set up proper meta tags for responsiveness

### Step 2: CSS Styling
- [ ] Create style.css with CSS variables
- [ ] Implement responsive grid/flex layouts
- [ ] Add all color and typography styles
- [ ] Create animations and hover effects
- [ ] Build mobile responsive styles

### Step 3: JavaScript Functionality
- [ ] Create main.js
- [ ] Implement sticky navbar
- [ ] Add smooth scrolling
- [ ] Build mobile menu toggle
- [ ] Add scroll animations
- [ ] Form validation
- [ ] WhatsApp integration

### Step 4: Testing & Refinement
- [ ] Test on all screen sizes
- [ ] Verify all animations work
- [ ] Check form validation
- [ ] Ensure accessibility

---

## External Resources

### Fonts (Google Fonts)
- Playfair Display: https://fonts.google.com/specimen/Playfair+Display
- Poppins: https://fonts.google.com/specimen/Poppins

### Icons (Font Awesome CDN)
- https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css

### Placeholder Images
- Use Unsplash/Pexels for cake images
- https://images.unsplash.com/photo-1578985545062-69928b1d9587 (cake)
- https://images.unsplash.com/photo-1535141192574-5d4897c12636 (wedding cake)
- https://images.unsplash.com/photo-1563729768-6af7c46b6eb5 (birthday cake)
- https://images.unsplash.com/photo-1627834377411-8da5f4f09de8 (custom cake)

---

## Acceptance Criteria

1. ✅ Website loads without errors
2. ✅ All 6 sections are visible and properly styled
3. ✅ Navigation is sticky and functional
4. ✅ Smooth scrolling works for all menu links
5. ✅ Mobile menu opens/closes properly
6. ✅ All hover effects work on buttons and cards
7. ✅ Gallery displays images in grid layout
8. ✅ Contact form has validation
9. ✅ WhatsApp button links to WhatsApp
10. ✅ Fully responsive on mobile, tablet, desktop
11. ✅ Animations are smooth and not jarring
12. ✅ Color scheme matches soft pink/white/pastel theme
