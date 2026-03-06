# 🍕 Inferno Pizza - Restaurant Website

A complete, fully-functional, single-file restaurant website built with vanilla HTML, CSS, and JavaScript.

## 📋 Overview

This project is a professional restaurant website inspired by a modern pizza establishment. It features a bold, energetic design with smooth animations, responsive layout, and interactive elements.

**File:** `pizza-restaurant.html` (single, self-contained file)

## ✨ Features

### Pages & Sections

1. **Navigation Bar** - Fixed header with smooth scrolling links
   - Logo with animated pizza icon
   - Responsive mobile menu with hamburger toggle
   - Hover effects on navigation links

2. **Hero Section** - Eye-catching landing page
   - Large, bold headline with gradient text
   - Call-to-action buttons
   - Animated scroll indicator
   - Animated background gradients

3. **Menu Section** - Comprehensive food catalog
   - 16 pre-loaded menu items across 5 categories:
     - Pizza (6 varieties)
     - Appetizers (4 options)
     - Desserts (3 options)
     - Beverages (3 options)
   - Filter buttons to view by category
   - Hover animations on menu cards
   - Price and descriptions for each item
   - Emoji visual indicators
   - Category tags (Vegetarian, Spicy, Meat, etc.)

4. **About Section** - Restaurant information
   - Restaurant story and background
   - 4 feature highlights with icons
   - Brand values display
   - Two-column layout with decorative image

5. **Contact & Reservation Section** - Customer engagement
   - Restaurant contact information (address, phone, email)
   - Operating hours display
   - **Complete reservation form with:**
     - Full form validation
     - Email format validation
     - Phone number validation
     - Date/time picker
     - Number of guests selector
     - Special requests textarea
     - Success/error messages
     - Form submission handling

6. **Footer** - Professional closing
   - Copyright information
   - Brand messaging

### Interactive Features

- **Smooth scrolling** - All navigation links use smooth scroll behavior
- **Form validation** - Real-time input validation with error messages
  - Required field checking
  - Email format validation
  - Phone number validation
  - Date validation (no past dates)
  - User-friendly error messages
- **Mobile menu** - Toggle navigation on small screens
- **Hover animations** - Cards lift up on hover
- **Filter functionality** - Category-based menu filtering
- **Responsive design** - Works perfectly on desktop, tablet, and mobile
- **Animated badges** - Bouncing elements for emphasis
- **Dynamic content** - Menu items rendered with JavaScript
- **Success feedback** - Confirmation messages after form submission

## 🎨 Design Highlights

- **Bold Color Scheme:**
  - Primary: Vibrant Orange (#FF5722)
  - Secondary: Deep Black (#000000)
  - Accent: Gold (#FFD700)

- **Modern Typography:**
  - Large, impactful headlines
  - Clear hierarchy with varied font sizes
  - Consistent font weights for readability

- **Animations & Effects:**
  - Spinning pizza logo
  - Bouncing badges
  - Floating scroll indicator
  - Smooth card transitions
  - Staggered menu item reveals
  - Gradient overlays and effects

- **Spacing & Layout:**
  - CSS Grid for responsive menu
  - Flexbox for flexible component layouts
  - Generous padding and margins
  - Consistent spacing rhythm

## 📱 Responsive Breakpoints

- **Desktop (1024px+):** Full multi-column layouts, all features visible
- **Tablet (769px - 1023px):** Optimized grid layouts, touch-friendly
- **Mobile (480px - 768px):** Single column layouts, hamburger menu
- **Small Mobile (< 480px):** Minimal layout, optimized text sizes

## 🛠️ How to Use

### Setup Instructions

1. **Download the file**
   - Save `pizza-restaurant.html` to your computer

2. **Open in browser**
   - Double-click the file to open in your default browser
   - OR right-click → "Open with" → choose your preferred browser
   - Recommended browsers: Chrome, Firefox, Safari, Edge (all modern versions)

3. **No installation required**
   - This is a standalone HTML file
   - No server or build tools needed
   - Works completely offline

### Customization Guide

#### Change Restaurant Name & Contact Info

Find and replace these values in the HTML:

```html
<!-- Navigation Logo -->
<span>INFERNO PIZZA</span>

<!-- Address -->
<p>123 Pizza Street<br>Downtown District<br>Food City, FC 12345</p>

<!-- Phone -->
<p>(555) 123-4567</p>

<!-- Email -->
<p>hello@infernoizza.com</p>
```

#### Modify Menu Items

Menu items are defined in the JavaScript section. Find the `menuItems` array and edit:

```javascript
{
    id: 1,
    name: 'Margherita',
    category: 'pizza',
    price: '$14.99',
    description: 'Fresh mozzarella, basil, tomato sauce...',
    emoji: '🍅',
    tags: ['Vegetarian', 'Classic']
}
```

Add new items by duplicating an entry and incrementing the `id`.

#### Change Colors

Edit the CSS variables at the top of the `<style>` section:

```css
:root {
    --primary: #FF5722;        /* Main orange color */
    --primary-dark: #E64A19;   /* Darker orange */
    --secondary: #000;         /* Black */
    --accent: #FFD700;         /* Gold */
    --text-light: #FFFFFF;     /* White */
    --text-dark: #333;         /* Dark gray */
    --bg-light: #F5F5F5;       /* Light gray */
}
```

#### Update Operating Hours

Find the hours section in the HTML:

```html
<div class="hour-item">
    <span>Monday - Friday</span>
    <span>11am - 11pm</span>
</div>
```

#### Modify Text Content

All text content (descriptions, about section, etc.) can be edited directly in the HTML.

## 📄 File Structure

The entire website is contained in a single `pizza-restaurant.html` file with:

- **HTML** (Lines 1-370): Semantic structure with sections for each page
- **CSS** (Lines 372-800): Complete styling with animations and responsive design
- **JavaScript** (Lines 802-end): Interactive functionality and form handling

### Key JavaScript Functions

- `renderMenuItems(filter)` - Renders menu items with optional filtering
- `showMessage(message, type)` - Displays form validation messages
- Mobile menu toggle and smooth scroll handling

## 🔧 Technical Details

### HTML5 Structure
- Semantic elements: `<section>`, `<nav>`, `<footer>`, `<form>`
- Proper heading hierarchy for accessibility
- Meta tags for responsive viewport

### CSS Features
- CSS Grid for menu layout
- Flexbox for component alignment
- CSS animations and transitions
- CSS variables for easy theming
- Mobile-first responsive design
- Gradient backgrounds and effects

### JavaScript Capabilities
- Form validation with regex patterns
- Event listeners for interactivity
- Dynamic content rendering
- DOM manipulation
- Local form handling (no backend required)

## 🚀 Deployment Options

### Local Use
- Simply save and open in a browser

### Upload to Web Server
- Upload `pizza-restaurant.html` to any web hosting service
- Access via your domain name

### GitHub Pages
1. Create a GitHub repository
2. Upload `pizza-restaurant.html` as `index.html`
3. Enable GitHub Pages in repository settings
4. Access via `https://yourusername.github.io/repo-name`

### Netlify / Vercel
- Drag and drop the file into the deployment area
- Get instant hosting with a custom domain

## ✅ Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎯 Features Summary

| Feature | Status |
|---------|--------|
| Responsive Design | ✅ Fully responsive |
| Mobile Menu | ✅ Hamburger toggle |
| Form Validation | ✅ Complete validation |
| Menu Filtering | ✅ Category-based |
| Smooth Scrolling | ✅ Implemented |
| Animations | ✅ Multiple effects |
| Contact Info | ✅ Complete section |
| Hours Display | ✅ Formatted display |
| Semantic HTML | ✅ Best practices |
| CSS Grid/Flexbox | ✅ Modern layout |
| No Dependencies | ✅ Pure HTML/CSS/JS |

## 📝 Customization Examples

### Add a New Category
1. Add new items to the `menuItems` array with a new category name
2. Optionally add a filter button in the HTML

### Change Theme Colors
Edit the `:root` CSS variables - all colors will update automatically throughout the site

### Add More Sections
Copy an existing section structure and modify the content and styling

### Enable Form Submission
The current form shows messages but doesn't send data. To integrate with a backend:
- Modify the form submission handler to send data to your server
- Use a service like Formspree, Basin, or Netlify Forms for free form handling

## 💡 Tips & Tricks

- **Fast Customization:** Use Find & Replace (Ctrl+F / Cmd+F) to change business names throughout
- **Preview Changes:** Save and refresh your browser to see CSS changes immediately
- **Mobile Testing:** Use browser DevTools (F12) → Toggle Device Toolbar to test responsiveness
- **Color Testing:** Use online color palette generators to create custom color schemes
- **Menu Expansion:** The menu grid automatically adjusts to accommodate more items

## 🎓 Learning Resources

This project demonstrates:
- Semantic HTML5 structure
- CSS Grid and Flexbox layouts
- CSS animations and transitions
- CSS custom properties (variables)
- JavaScript DOM manipulation
- Form validation techniques
- Responsive design patterns
- Event handling and listeners

Perfect for learning modern web development!

## 📞 Support

For issues or questions:
1. Check browser console (F12) for any JavaScript errors
2. Verify all HTML/CSS syntax if making edits
3. Test in a different browser to rule out compatibility issues
4. Ensure images/emojis load correctly (they're built-in, so should always work)

## 📄 License

This website template is free to use and modify for personal or commercial projects.

---

**Enjoy building your restaurant website! 🍕🔥**
