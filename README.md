# Agni - ML & Data Science Portfolio Website

A modern, responsive portfolio website designed specifically for showcasing machine learning and data science projects. Built with HTML, CSS, and JavaScript, featuring beautiful animations and interactive elements.

## 🌟 Features

- **Modern Design**: Clean, professional layout with gradient backgrounds and smooth animations
- **Responsive**: Fully responsive design that works on all devices
- **Interactive Elements**: Hover effects, smooth scrolling, and animated skill bars
- **Project Showcase**: Beautiful cards to display your ML/DS projects
- **Skills Visualization**: Animated progress bars for technical skills
- **Contact Form**: Functional contact form with validation
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Performance Optimized**: Smooth animations and efficient code

## 📁 File Structure

```
MyWebsite/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## 🚀 Getting Started

1. **Open the website**: Simply open `index.html` in your web browser
2. **Local development**: Use a local server for the best experience:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   ```

## 🎨 Customization Guide

### Personal Information

Edit the following sections in `index.html`:

#### Hero Section
```html
<h1 class="hero-title">
    <span class="gradient-text">Your Name</span>
    <span class="gradient-text">& Data Science</span>
</h1>
<p class="hero-subtitle">Your tagline here</p>
```

#### About Section
```html
<p class="about-description">
    Your personal description here...
</p>
```

#### Contact Information
```html
<div class="contact-item">
    <i class="fas fa-envelope"></i>
    <div>
        <h4>Email</h4>
        <p>your.email@example.com</p>
    </div>
</div>
```

### Projects

To add your own projects, duplicate the project card structure:

```html
<div class="project-card" data-category="ml">
    <div class="project-image">
        <div class="project-overlay">
            <div class="project-links">
                <a href="YOUR_LIVE_DEMO_URL" class="project-link">
                    <i class="fas fa-external-link-alt"></i>
                </a>
                <a href="YOUR_GITHUB_URL" class="project-link">
                    <i class="fab fa-github"></i>
                </a>
            </div>
        </div>
        <div class="project-placeholder">
            <i class="fas fa-brain"></i> <!-- Change icon as needed -->
        </div>
    </div>
    <div class="project-content">
        <h3 class="project-title">Your Project Title</h3>
        <p class="project-description">Your project description here...</p>
        <div class="project-tags">
            <span class="tag">Python</span>
            <span class="tag">TensorFlow</span>
            <!-- Add more tags -->
        </div>
    </div>
</div>
```

### Skills

Update your skills in the skills section:

```html
<div class="skill-item">
    <span class="skill-name">Your Skill</span>
    <div class="skill-bar">
        <div class="skill-progress" style="width: 85%"></div>
    </div>
</div>
```

### Statistics

Update the statistics in the about section:

```html
<div class="stat">
    <span class="stat-number">50+</span>
    <span class="stat-label">Projects Completed</span>
</div>
```

## 🎨 Styling Customization

### Colors

The website uses a beautiful gradient color scheme. To change colors, edit the CSS variables in `styles.css`:

```css
/* Main gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Accent gradient */
background: linear-gradient(135deg, #ffd89b, #19547b);
```

### Fonts

The website uses Inter font from Google Fonts. To change fonts:

1. Update the Google Fonts link in `index.html`
2. Change the font-family in `styles.css`:

```css
body {
    font-family: 'Your Font', sans-serif;
}
```

## 📱 Adding Your Projects

### Project Categories

Projects are categorized using `data-category` attributes:
- `ml` - Machine Learning projects
- `ds` - Data Science projects

### Project Icons

Available Font Awesome icons for projects:
- `fas fa-brain` - Neural Networks
- `fas fa-chart-line` - Analytics
- `fas fa-language` - NLP
- `fas fa-users` - Clustering
- `fas fa-robot` - AI/ML
- `fas fa-database` - Big Data

### Adding Project Images

To add actual project images instead of icons:

1. Create an `images/` folder
2. Add your project images
3. Replace the placeholder div with an img tag:

```html
<div class="project-image">
    <img src="images/your-project-image.jpg" alt="Project Name">
    <!-- ... rest of overlay code ... -->
</div>
```

## 🔧 Advanced Customization

### Adding New Sections

To add a new section, follow this structure:

```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">Section Title</h2>
        <!-- Your content here -->
    </div>
</section>
```

### Custom Animations

Add custom CSS animations in `styles.css`:

```css
@keyframes yourAnimation {
    0% { /* initial state */ }
    100% { /* final state */ }
}

.your-element {
    animation: yourAnimation 2s ease-in-out infinite;
}
```

### JavaScript Functionality

Add custom JavaScript functionality in `script.js`:

```javascript
// Your custom code here
document.addEventListener('DOMContentLoaded', () => {
    // Initialize your features
});
```

## 📊 Performance Tips

1. **Optimize Images**: Use compressed images for better loading times
2. **Minimize HTTP Requests**: Combine CSS and JS files for production
3. **Use CDN**: Consider using CDN for external libraries
4. **Lazy Loading**: Implement lazy loading for images if you have many

## 🚀 Deployment

### GitHub Pages

1. Create a GitHub repository
2. Upload your files
3. Go to Settings > Pages
4. Select source branch (usually `main`)
5. Your site will be available at `https://username.github.io/repository-name`

### Netlify

1. Drag and drop your website folder to [Netlify](https://netlify.com)
2. Your site will be deployed instantly
3. Get a custom domain if needed

### Vercel

1. Connect your GitHub repository to [Vercel](https://vercel.com)
2. Deploy automatically on every push
3. Get a custom domain and SSL certificate

## 🛠️ Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio. If you make improvements, consider sharing them with the community!

## 📞 Support

If you need help customizing your portfolio website, feel free to reach out or check the documentation above.

---

**Happy coding! 🚀** 