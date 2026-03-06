# 🚀 Quick Start Guide - Inferno Pizza Website

## Get Started in 30 Seconds

### Step 1: Open the File
1. Find `pizza-restaurant.html` on your computer
2. Double-click it → It opens in your browser
3. **That's it!** The website is ready to use

### Step 2: Customize (Optional)
- **Change the name:** Find "INFERNO PIZZA" and replace with your restaurant name
- **Update hours:** Edit the hours section with your times
- **Change phone:** Replace (555) 123-4567 with your number
- **Add items:** Duplicate menu items in the JavaScript section

### Step 3: Share
- Upload to a web hosting service, or
- Share the HTML file directly with others
- It works offline - no internet needed once loaded

---

## What's Included?

✅ **5 Full Sections**
- Home (Hero with CTAs)
- Menu (16 items, filterable)
- About (Restaurant info)
- Contact & Reservations (Full form)
- Footer

✅ **All Features**
- Mobile-responsive design
- Form validation
- Smooth animations
- Working filters
- Fully functional navigation

✅ **Everything in One File**
- No external files needed
- No setup required
- No dependencies
- Pure HTML, CSS, JavaScript

---

## How to Edit

### Using Notepad (Windows) or TextEdit (Mac)

1. Right-click `pizza-restaurant.html`
2. Select "Open with" → Notepad (Windows) or TextEdit (Mac)
3. Edit the content
4. Save the file
5. Refresh your browser to see changes

### Using a Code Editor (Recommended)

1. Download a free editor: VS Code, Sublime Text, or Notepad++
2. Drag and drop the file into the editor
3. Make your changes
4. Save (Ctrl+S / Cmd+S)
5. Refresh your browser

---

## Quick Edits

### Change Business Name
Find: `INFERNO PIZZA`
Replace: Your restaurant name

### Change Phone Number
Find: `(555) 123-4567`
Replace: Your phone number

### Change Colors
Find: `--primary: #FF5722;` in the `<style>` section
Replace: Any hex color code

### Add Menu Item
Copy this block and paste it in the `menuItems` array:

```javascript
{
    id: 17,
    name: 'Your Pizza Name',
    category: 'pizza',
    price: '$XX.XX',
    description: 'Your description here',
    emoji: '🍕',
    tags: ['Tag1', 'Tag2']
}
```

---

## Feature Highlights

### 🎯 Home Section
- Bold headline
- Call-to-action buttons
- Professional hero image

### 📋 Menu Section
- Browse by category (Pizza, Appetizers, Desserts, Drinks)
- Filter buttons
- Prices and descriptions
- Emoji icons for visual appeal

### 📍 About Section
- Restaurant story
- 4 key features
- Professional layout

### ✉️ Contact Section
- Complete contact information
- Operating hours
- **Reservation form with:**
  - Name, email, phone validation
  - Date and time picker
  - Number of guests selector
  - Special requests field
  - Success confirmation

### 📱 Mobile-Friendly
- Hamburger menu on small screens
- Touch-optimized buttons
- Responsive grid layout

---

## Common Customizations

### Add More Menu Categories

1. Find the `menuItems` array in JavaScript
2. Add items with a new category name, e.g., `category: 'sides'`
3. Add a filter button in the HTML:
   ```html
   <button class="filter-btn" data-filter="sides">Sides</button>
   ```

### Change the Theme Color

Edit this line in `<style>`:
```css
--primary: #FF5722;  /* Change to your color */
```

Popular colors:
- Green (`#4CAF50`)
- Blue (`#2196F3`)
- Red (`#F44336`)
- Purple (`#9C27B0`)

### Update Hours

Find this section and edit:
```html
<div class="hour-item">
    <span>Monday - Friday</span>
    <span>11am - 11pm</span>
</div>
```

---

## Keyboard Shortcuts

| Action | Windows | Mac |
|--------|---------|-----|
| Save | Ctrl+S | Cmd+S |
| Find/Replace | Ctrl+H | Cmd+H |
| Refresh Browser | Ctrl+R | Cmd+R |
| Hard Refresh (clear cache) | Ctrl+Shift+R | Cmd+Shift+R |
| Open DevTools | F12 | F12 |

---

## Troubleshooting

**Problem:** Website doesn't look right
- **Solution:** Hard refresh your browser (Ctrl+Shift+R or Cmd+Shift+R)

**Problem:** Menu items don't show
- **Solution:** Check browser console (F12) for JavaScript errors

**Problem:** Form doesn't work
- **Solution:** Ensure all required fields are filled with valid data

**Problem:** Mobile menu won't open
- **Solution:** Try a different browser or clear your browser cache

**Problem:** Changes aren't showing
- **Solution:** Make sure you saved the file and refreshed the browser

---

## Where to Host (Free Options)

1. **GitHub Pages** - Free, reliable, easy
   - Create GitHub account
   - Upload as `index.html`
   - Get a live URL

2. **Netlify** - Free, fast, simple
   - Drag and drop your file
   - Get instant hosting

3. **Vercel** - Free, optimized
   - Same as Netlify, different service

4. **Your Own Server** - Full control
   - Upload to any web hosting

---

## Support & Help

1. **Browser Console (F12):** Shows any errors
2. **Validate HTML:** www.validator.w3.org
3. **Test Responsiveness:** F12 → Toggle Device Toolbar
4. **Check Compatibility:** caniuse.com

---

## Next Steps

1. ✅ Download the file
2. ✅ Open it in your browser
3. ✅ Edit with Notepad/Code Editor
4. ✅ Customize for your restaurant
5. ✅ Upload to a web server (optional)
6. ✅ Share with customers!

---

**You now have a professional restaurant website! 🍕**

Questions? Everything you need is in the README.md file.

Happy customizing! 🎉
