# Personal Website - Web Developer Portfolio

A modern, responsive personal website built with HTML, CSS, and JavaScript. Perfect for showcasing your skills, projects, and experience as a web developer.

## Features

- 🎨 **Modern Design**: Clean, professional design with smooth animations
- 📱 **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- ⚡ **Fast Performance**: Optimized for speed and user experience
- 🎯 **SEO Friendly**: Semantic HTML structure for better search engine optimization
- 🌟 **Interactive Elements**: Smooth scrolling, hover effects, and animations
- 📧 **Contact Section**: Easy ways for potential clients to reach you

## Sections Included

1. **Hero Section**: Eye-catching introduction with call-to-action buttons
2. **About Section**: Personal information and skills showcase
3. **Projects Section**: Featured projects with technology tags
4. **Experience Section**: Professional timeline with detailed descriptions
5. **Contact Section**: Multiple ways to get in touch

## Getting Started

### 1. Customize Your Information

#### Personal Details

Edit `index.html` and replace the following placeholders:

```html
<!-- Replace "Your Name" with your actual name -->
<title>Your Name - Web Developer</title>
<h1 class="hero-title">Hi, I'm <span class="highlight">Your Name</span></h1>

<!-- Update your role/title -->
<h2 class="hero-subtitle">Full Stack Web Developer</h2>

<!-- Customize your description -->
<p class="hero-description">
  I create beautiful, functional, and user-centered digital experiences.
  Passionate about clean code and innovative solutions.
</p>
```

#### Contact Information

Update the contact section with your actual details:

```html
<a href="mailto:your.email@example.com" class="contact-link">
  <i class="fas fa-envelope"></i>
  your.email@example.com
</a>
<a
  href="https://linkedin.com/in/yourprofile"
  class="contact-link"
  target="_blank"
>
  <i class="fab fa-linkedin"></i>
  LinkedIn
</a>
<a href="https://github.com/yourusername" class="contact-link" target="_blank">
  <i class="fab fa-github"></i>
  GitHub
</a>
```

#### Skills Section

Update the skills in the About section to match your expertise:

```html
<div class="skill-category">
  <h4>Frontend</h4>
  <ul>
    <li>HTML5 & CSS3</li>
    <li>JavaScript (ES6+)</li>
    <li>React.js</li>
    <li>Vue.js</li>
    <li>TypeScript</li>
  </ul>
</div>
```

#### Projects

Replace the sample projects with your actual work:

```html
<div class="project-card">
  <div class="project-image">
    <div class="project-placeholder">
      <i class="fas fa-laptop-code"></i>
    </div>
  </div>
  <div class="project-content">
    <h3>Your Project Name</h3>
    <p>Description of your project and what it does.</p>
    <div class="project-tech">
      <span class="tech-tag">React</span>
      <span class="tech-tag">Node.js</span>
      <span class="tech-tag">MongoDB</span>
    </div>
    <div class="project-links">
      <a href="https://github.com/yourusername/project" class="project-link">
        <i class="fab fa-github"></i> Code
      </a>
      <a href="https://yourproject.com" class="project-link">
        <i class="fas fa-external-link-alt"></i> Live
      </a>
    </div>
  </div>
</div>
```

#### Experience

Update the timeline with your work history:

```html
<div class="timeline-item">
  <div class="timeline-marker"></div>
  <div class="timeline-content">
    <div class="timeline-header">
      <h3>Your Job Title</h3>
      <span class="company">Company Name</span>
      <span class="period">2022 - Present</span>
    </div>
    <p>Description of your role and responsibilities.</p>
    <ul>
      <li>Key achievement 1</li>
      <li>Key achievement 2</li>
      <li>Key achievement 3</li>
    </ul>
  </div>
</div>
```

### 2. Add Your Profile Picture

Replace the placeholder icon with your actual profile picture:

1. Add your image to the project folder
2. Update the hero section:

```html
<div class="profile-card">
  <img src="your-photo.jpg" alt="Your Name" class="profile-avatar" />
</div>
```

3. Update the CSS for the profile avatar:

```css
.profile-avatar {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 20px;
}
```

### 3. Customize Colors and Styling

The website uses a modern color scheme that you can customize in `styles.css`:

```css
/* Primary colors */
--primary-color: #2563eb;
--secondary-color: #7c3aed;
--accent-color: #fbbf24;

/* Background colors */
--bg-light: #f8fafc;
--bg-dark: #1f2937;

/* Text colors */
--text-primary: #1f2937;
--text-secondary: #4b5563;
```

## Deployment Options

### Option 1: GitHub Pages (Free)

1. Create a new repository on GitHub
2. Upload your website files
3. Go to Settings > Pages
4. Select source branch (usually `main`)
5. Your site will be available at `https://yourusername.github.io/repository-name`

### Option 2: Netlify (Free)

1. Sign up for Netlify
2. Drag and drop your website folder
3. Your site will be deployed instantly
4. You can connect a custom domain later

### Option 3: Vercel (Free)

1. Sign up for Vercel
2. Connect your GitHub repository
3. Deploy automatically on every push

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance Tips

1. **Optimize Images**: Compress images before adding them
2. **Minimize HTTP Requests**: Combine CSS/JS files if needed
3. **Use CDN**: Font Awesome and Google Fonts are already loaded from CDN
4. **Enable Compression**: Enable gzip compression on your server

## Customization Ideas

- Add a blog section
- Include testimonials from clients
- Add a resume download button
- Integrate with a contact form service
- Add dark mode toggle
- Include social media feeds
- Add a portfolio gallery

## File Structure

```
personal-website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
├── README.md           # This file
└── images/             # Add your images here
    └── your-photo.jpg
```

## Support

If you need help customizing your website or have questions, feel free to:

1. Check the comments in the code files
2. Review the HTML structure for guidance
3. Modify the CSS variables for easy color changes
4. Add or remove sections as needed

## License

This project is open source and available under the [MIT License](LICENSE).

---

**Happy coding! 🚀**

Your personal website is now ready to showcase your skills and attract potential clients or employers.
