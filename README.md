# Elite Auto Care - Static Website

A modern, responsive website for an auto service business, designed for deployment on GitHub Pages.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with smooth animations
- **Interactive Hero Slider**: Auto-advancing carousel with manual controls
- **Service Showcase**: Comprehensive display of all services offered
- **Location Information**: Two locations with complete details
- **Brand Partnerships**: Displays trusted brands and products used
- **Smooth Navigation**: Sticky header with smooth scrolling
- **Mobile Menu**: Hamburger menu for mobile devices
- **SEO Optimized**: Semantic HTML with proper structure

## File Structure

```
elite-auto-care/
│
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # Interactive functionality
└── README.md           # This file
```

## Deployment to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository (e.g., `elite-auto-care`)
4. Make it Public
5. Click "Create repository"

### Step 2: Upload Files

**Option A: Using GitHub Web Interface**
1. Click "uploading an existing file"
2. Drag and drop all files (index.html, styles.css, script.js, README.md)
3. Click "Commit changes"

**Option B: Using Git Command Line**
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings"
3. Click "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Select branch: `main` and folder: `/ (root)`
6. Click "Save"
7. Wait a few minutes for deployment
8. Your site will be live at: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

## Customization Guide

### Updating Contact Information

Edit `index.html` and find these sections to update:

**Phone Numbers:**
```html
<a href="tel:555-123-4567" class="phone-number">555-123-4567</a>
```

**Locations:**
```html
<p class="location-address">123 Main Street, Downtown</p>
<p class="location-phone">Direct: (555) 123-4567</p>
```

### Changing Colors

Edit `styles.css` at the top (CSS variables):
```css
:root {
    --primary-color: #FF6B35;      /* Main accent color */
    --secondary-color: #004E89;     /* Secondary color */
    --accent-color: #1A659E;        /* Additional accent */
}
```

### Updating Logo

The logo is created with SVG in the HTML. To replace it:
1. Create your logo as an image (PNG, JPG, or SVG)
2. Replace the `<svg>` section in `index.html` with:
```html
<img src="your-logo.png" alt="Elite Auto Care" height="80">
```

### Adding Real Images

Replace placeholder location images by:
1. Adding image files to your repository
2. Updating the location-image section:
```html
<div class="location-image">
    <img src="location1.jpg" alt="Downtown Location">
</div>
```

### Modifying Services

Find the services section and add/remove service cards:
```html
<div class="service-card">
    <div class="service-icon">🔧</div>
    <h3>Your Service Name</h3>
    <p>Service description here</p>
</div>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Minimal dependencies (no external libraries except Google Fonts)
- Optimized CSS and JavaScript
- Fast load times
- Smooth animations

## Accessibility

- Semantic HTML5
- ARIA labels for interactive elements
- Keyboard navigation support
- Responsive text sizing

## License

Free to use and modify for your business needs.

## Support

For issues or questions about deployment, refer to [GitHub Pages Documentation](https://docs.github.com/pages).

---

**Built with ❤️ for Elite Auto Care**
