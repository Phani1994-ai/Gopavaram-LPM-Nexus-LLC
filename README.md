# Gopavaram LPM Nexus LLC Website

A professional, modern website for Gopavaram LPM Nexus LLC, designed to showcase business services and facilitate client connections.

## Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **Modern Aesthetics**: Elegant design with sophisticated color palette and typography
- **Smooth Animations**: Engaging scroll animations and hover effects
- **Contact Information**: Easy access to phone and email contact details
- **Service Showcase**: Detailed presentation of business services
- **GitHub Pages Ready**: Configured for free hosting on GitHub Pages

## Contact Information

- **Phone**: [+91-9490147218](tel:+919490147218)
- **Email**: [hr@gopavvramlpmnexus.com](mailto:hr@gopavvramlpmnexus.com)

## Quick Start - Deploy to GitHub Pages

### Step 1: Create a GitHub Account
1. Go to [github.com](https://github.com)
2. Sign up for a free account if you don't have one

### Step 2: Create a New Repository
1. Click the "+" icon in the top right corner
2. Select "New repository"
3. Name it: `gopavaram-lpm-nexus` (or any name you prefer)
4. Make it **Public**
5. Click "Create repository"

### Step 3: Upload Your Files
1. Click "uploading an existing file"
2. Drag and drop all the website files:
   - `index.html`
   - `styles.css`
   - `script.js`
   - `README.md`
3. Click "Commit changes"

### Step 4: Enable GitHub Pages
1. Go to your repository Settings
2. Click on "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Select "main" branch and "/ (root)" folder
5. Click "Save"

### Step 5: Access Your Website
Your website will be live at:
```
https://[your-username].github.io/[repository-name]
```

For example: `https://yourname.github.io/gopavaram-lpm-nexus`

It may take a few minutes for the site to become available.

## File Structure

```
├── index.html          # Main HTML file
├── styles.css          # Stylesheet with all design
├── script.js           # JavaScript for interactivity
└── README.md          # This file
```

## Customization

### Updating Contact Information
Edit the contact details in `index.html`:
- Phone number: Line 186-187 and 283-284
- Email: Line 194-195 and 288-289

### Changing Colors
Edit CSS variables in `styles.css` (lines 1-20):
```css
--primary: #0a2540;        /* Main brand color */
--accent: #d4af37;         /* Accent/highlight color */
```

### Modifying Content
- **Hero Section**: Lines 42-63 in `index.html`
- **About Section**: Lines 66-109 in `index.html`
- **Services**: Lines 112-204 in `index.html`

### Adding Your Logo
1. Create a `logo.png` file
2. Add to repository
3. Update line 13 in `index.html`:
```html
<img src="logo.png" alt="Gopavaram LPM Nexus LLC">
```

## Form Integration (Optional)

The contact form currently shows a demo message. To make it functional:

### Option 1: Formspree (Recommended)
1. Sign up at [formspree.io](https://formspree.io)
2. Create a new form
3. Update the form in `index.html` (line 212):
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" class="contact-form">
```

### Option 2: EmailJS
1. Sign up at [emailjs.com](https://www.emailjs.com)
2. Follow their integration guide
3. Update `script.js` with EmailJS code

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript
- Google Fonts (Outfit & Cormorant Garamond)

## Performance

- Lightweight and fast loading
- Optimized CSS and JavaScript
- Minimal external dependencies

## License

© 2026 Gopavaram LPM Nexus LLC. All rights reserved.

## Support

For technical support or questions about the website, please contact:
- Email: hr@gopavvramlpmnexus.com
- Phone: +91-9490147218

---

Built with attention to detail and modern web standards.
