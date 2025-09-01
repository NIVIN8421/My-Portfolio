# Modern Portfolio Website

A beautiful, responsive portfolio website built with HTML, CSS, and JavaScript featuring modern design, smooth animations, and interactive elements.

## 🌟 Features

- **Responsive Design** - Works perfectly on all devices (desktop, tablet, mobile)
- **Dark/Light Theme Toggle** - Switch between themes with persistent storage
- **Smooth Animations** - Fade-in, slide-in, and parallax effects
- **Interactive Elements** - Hover effects, skill interactions, and form handling
- **Modern UI** - Glassmorphism effects, gradients, and clean typography
- **Performance Optimized** - Throttled scroll events and efficient animations
- **Accessibility** - Semantic HTML and keyboard navigation support

## 🚀 Quick Start

1. **Clone or Download** the files to your local machine
2. **Open** `index.html` in your web browser
3. **Customize** the content to match your personal information
4. **Deploy** to your preferred hosting service

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML structure
├── styles.css          # All styling and animations
├── script.js           # Interactive functionality
└── README.md           # This file
```

## 🎨 Customization Guide

### Personal Information

Edit the following sections in `index.html`:

#### Hero Section
```html
<h1 class="hero-title">
    Hi, I'm <span class="highlight">Your Name</span>
</h1>
<p class="hero-subtitle">Full Stack Developer & Creative Problem Solver</p>
```

#### About Section
```html
<p>
    I'm a passionate developer with a love for creating meaningful digital experiences. 
    With expertise in modern web technologies, I bring ideas to life through clean, 
    efficient code and intuitive user interfaces.
</p>
```

#### Contact Information
```html
<div class="contact-method">
    <i class="fas fa-envelope"></i>
    <span>your.email@example.com</span>
</div>
<div class="contact-method">
    <i class="fas fa-phone"></i>
    <span>+1 (555) 123-4567</span>
</div>
```

### Skills & Technologies

Update the skills section with your expertise:

```html
<div class="skill-item" data-skill="Your Skill">
    <i class="fab fa-your-icon"></i>
    <span>Your Skill</span>
</div>
```

### Projects

Replace the sample projects with your own:

```html
<div class="project-card">
    <div class="project-image">
        <div class="project-placeholder">
            <i class="fas fa-laptop-code"></i>
        </div>
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description goes here.</p>
        <div class="project-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
        </div>
        <div class="project-links">
            <a href="your-demo-link" class="project-link">
                <i class="fas fa-external-link-alt"></i>
                Live Demo
            </a>
            <a href="your-github-link" class="project-link">
                <i class="fab fa-github"></i>
                Code
            </a>
        </div>
    </div>
</div>
```

### Social Links

Update your social media links:

```html
<div class="social-links">
    <a href="your-github" class="social-link">
        <i class="fab fa-github"></i>
    </a>
    <a href="your-linkedin" class="social-link">
        <i class="fab fa-linkedin"></i>
    </a>
    <!-- Add more social links as needed -->
</div>
```

## 🎯 Color Customization

The website uses CSS custom properties for easy color customization. Edit the color variables in `styles.css`:

### Light Theme Colors
```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #8b5cf6;    /* Secondary brand color */
    --accent-color: #06b6d4;       /* Accent color */
    --text-primary: #1f2937;       /* Primary text color */
    --text-secondary: #6b7280;     /* Secondary text color */
    --bg-primary: #ffffff;         /* Main background */
    --bg-secondary: #f9fafb;       /* Secondary background */
    --bg-tertiary: #f3f4f6;        /* Tertiary background */
    --border-color: #e5e7eb;       /* Border color */
}
```

### Dark Theme Colors
```css
[data-theme="dark"] {
    --primary-color: #818cf8;
    --secondary-color: #a78bfa;
    --accent-color: #22d3ee;
    --text-primary: #f9fafb;
    --text-secondary: #d1d5db;
    --bg-primary: #111827;
    --bg-secondary: #1f2937;
    --bg-tertiary: #374151;
    --border-color: #4b5563;
}
```

## 🔧 Advanced Customization

### Adding New Sections

1. Add the HTML structure in `index.html`
2. Add corresponding styles in `styles.css`
3. Add animations in `script.js` if needed

### Custom Animations

Add new animation classes in `styles.css`:

```css
.your-animation {
    opacity: 0;
    transform: translateY(30px);
    transition: all 0.6s ease;
}

.your-animation.visible {
    opacity: 1;
    transform: translateY(0);
}
```

### Form Integration

The contact form currently simulates submission. To integrate with a real backend:

1. Replace the form submission logic in `script.js`
2. Add your form handling service (Formspree, Netlify Forms, etc.)
3. Update the success/error handling

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 🚀 Deployment

### GitHub Pages
1. Push your code to a GitHub repository
2. Go to Settings > Pages
3. Select source branch (usually `main`)
4. Your site will be available at `https://username.github.io/repository-name`

### Netlify
1. Drag and drop your project folder to Netlify
2. Or connect your GitHub repository
3. Your site will be deployed automatically

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in your project directory
3. Follow the prompts

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📞 Support

If you need help customizing your portfolio, feel free to reach out!

---

**Made with ❤️ for developers who want to showcase their work beautifully.**
