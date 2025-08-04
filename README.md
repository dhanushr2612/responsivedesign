# Responsive Website with Hamburger Menu

A modern, responsive website that adapts to different screen sizes using CSS media queries and features a mobile-friendly hamburger navigation menu.

## Features

### 🎨 **Responsive Design**
- **Desktop**: Full navigation menu with horizontal layout
- **Tablet (≤768px)**: Hamburger menu with slide-out navigation
- **Mobile (≤480px)**: Optimized layout for small screens
- **Extra Small (≤320px)**: Compact design for very small devices

### 📱 **Mobile Navigation**
- Hamburger menu that transforms into an "X" when active
- Smooth slide-out animation for mobile menu
- Touch-friendly navigation links
- Auto-close when clicking outside or selecting a link

### 🎯 **Key Sections**
1. **Hero Section**: Full-screen landing with call-to-action
2. **About Section**: Two-column layout (stacks on mobile)
3. **Services Section**: Responsive grid of service cards
4. **Contact Section**: Contact form with information sidebar
5. **Footer**: Simple footer with copyright

### ✨ **Interactive Features**
- Smooth scrolling navigation
- Hover effects on buttons and cards
- Form validation
- Scroll-triggered navbar transparency
- Intersection Observer animations

## File Structure

```
├── index.html          # Main HTML structure
├── styles.css          # Responsive CSS with media queries
├── script.js           # JavaScript for hamburger menu and interactions
└── README.md           # Project documentation
```

## CSS Media Queries

### Breakpoints
- **1200px**: Large desktop adjustments
- **768px**: Tablet - hamburger menu activation
- **480px**: Mobile phone optimizations
- **320px**: Extra small screen adjustments

### Responsive Features
- **Navigation**: Horizontal menu → Hamburger menu
- **Grid Layouts**: Multi-column → Single column
- **Typography**: Responsive font sizes
- **Spacing**: Adjusted padding and margins
- **Images**: Responsive sizing

## Usage

1. Open `index.html` in a web browser
2. Test responsiveness by resizing the browser window
3. On mobile devices or narrow screens, the hamburger menu will appear
4. Click the hamburger icon to toggle the mobile navigation

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Flexbox, Grid, Media Queries, Animations
- **JavaScript (ES6+)**: DOM manipulation, Event handling
- **Font Awesome**: Icons for services section

## Customization

### Colors
The website uses a modern color scheme that can be easily customized:
- Primary: `#2c3e50` (Dark Blue)
- Secondary: `#3498db` (Blue)
- Accent: `#e74c3c` (Red)
- Background: `#f8f9fa` (Light Gray)

### Adding New Sections
1. Add HTML structure in `index.html`
2. Style with CSS in `styles.css`
3. Add responsive breakpoints as needed
4. Include any JavaScript functionality in `script.js`

## Performance Features

- CSS animations using `transform` and `opacity`
- Efficient event delegation
- Minimal JavaScript footprint
- Optimized media queries
- Smooth scrolling with native browser support

## Future Enhancements

- Dark mode toggle
- More interactive animations
- Contact form backend integration
- Image optimization
- Progressive Web App features 