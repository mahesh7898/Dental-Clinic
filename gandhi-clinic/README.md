# Mahesh Clinic - Dental Care Website

A modern, responsive website for Mahesh Clinic, a professional dental care center. The website showcases services, team information, and provides an appointment booking system.

## Live Preview

Open `index.html` in your browser to view the website.

## Features

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean, professional design with smooth animations
- **Appointment Booking** - Interactive form with client-side validation
- **Mobile Navigation** - Hamburger menu for mobile devices
- **Smooth Scrolling** - Enhanced user experience with scroll animations
- **SVG Icons** - Lightweight, scalable vector graphics throughout

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Home page with hero, features, services, testimonials, and CTA |
| `about.html` | About page with clinic story, values, and team members |
| `services.html` | Services page with detailed dental service descriptions |
| `contact.html` | Contact page with appointment form and clinic information |

## Project Structure

```
gandhi-clinic/
├── index.html          # Home page
├── about.html          # About us page
├── services.html       # Services page
├── contact.html        # Contact & appointment page
├── css/
│   └── style.css       # All styles (940 lines)
├── js/
│   └── main.js         # JavaScript functionality (102 lines)
└── images/
    └── logo.svg        # Clinic logo (SVG)
```

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom properties (variables), Grid, Flexbox, animations
- **JavaScript (ES6+)** - Vanilla JS, no dependencies
- **Google Fonts** - Inter (body) + Poppins (headings)
- **SVG** - Custom logo and inline icons

## CSS Features

- CSS Custom Properties for theming
- CSS Grid for layout
- Flexbox for component alignment
- Smooth transitions and hover effects
- Intersection Observer for scroll animations
- Mobile-first responsive breakpoints:
  - `992px` - Tablet
  - `768px` - Mobile
  - `480px` - Small mobile

## Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary | `#0D9488` | Buttons, accents, icons |
| Primary Dark | `#115E59` | Hover states, footer |
| Primary Light | `#CCFBF1` | Backgrounds, gradients |
| Accent | `#14B8A6` | Secondary accents |
| Gray 900 | `#111827` | Footer background |
| Gray 800 | `#1F2937` | Body text |

## JavaScript Functionality

1. **Mobile Navigation** - Toggle hamburger menu on click
2. **Form Validation** - Validates required fields, email format, and phone format
3. **Date Input** - Sets minimum date to today for appointment booking
4. **Scroll Effects** - Header shadow changes on scroll
5. **Smooth Scrolling** - Anchor links scroll smoothly to sections
6. **Intersection Observer** - Animates cards on scroll into view

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## How to Use

1. Clone or download the project files
2. Open `index.html` in a web browser
3. Navigate through pages using the navigation menu
4. Fill out the appointment form on the Contact page

## Customization

### Colors
Edit the CSS variables in `css/style.css` under `:root`:

```css
:root {
  --primary: #0D9488;
  --primary-dark: #115E59;
  --primary-light: #CCFBF1;
  --accent: #14B8A6;
}
```

### Content
Edit the HTML files directly to update:
- Clinic name and description
- Services offered
- Team member information
- Contact details
- Testimonials

### Logo
Replace `images/logo.svg` with your own SVG logo. Recommended dimensions: 200x60px.

## License

This project is for personal/commercial use.

---

**Built with care for Mahesh Clinic**
