# Madaya Hope - Professional Portfolio

A modern, responsive portfolio website designed for IT students seeking internship opportunities.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Hover effects, smooth scrolling, and dynamic navigation
- **Contact Form**: Functional contact form with validation
- **Skills Showcase**: Organized display of technical skills and competencies
- **Project Portfolio**: Dedicated section for academic and personal projects
- **Professional Sections**: About, Skills, Projects, and Contact sections

## Customization Guide

### 1. Personal Information
Update the following in `index.html`:

- **Name**: Replace "Madaya Hope" throughout the file
- **Email**: Update `madaya.hope@example.com` in the contact section
- **Phone**: Replace `+256 XXX XXX XXX` with your actual phone number
- **Location**: Update "Mukono, Uganda" if different
- **University**: Modify "Uganda Christian University" if attending elsewhere

### 2. Profile Photo
Replace the placeholder profile icon:
- Add your professional photo to the project folder
- Update the `.profile-placeholder` section in `index.html` to use your image:
```html
<div class="hero-image">
    <img src="your-photo.jpg" alt="Madaya Hope" class="profile-image">
</div>
```

### 3. Skills Section
Modify the skills in `index.html`:
- Add or remove programming languages
- Update web technologies based on your experience
- Customize database and tools section
- Adjust other skills as needed

### 4. Projects Section
Update the project cards:
- Replace example projects with your actual work
- Add GitHub links to your repositories
- Include live demo links if available
- Update technology tags to match your projects

### 5. Social Media Links
Update social media URLs in the contact section:
- LinkedIn profile
- GitHub profile
- Twitter/X profile
- Add or remove platforms as needed

### 6. Colors and Styling
Customize the color scheme in `styles.css`:
- Primary color: `#2563eb` (blue)
- Secondary color: `#fbbf24` (yellow)
- Background gradients in `.hero` section
- Update colors to match your personal brand

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript**: Interactive functionality and animations
- **Font Awesome**: Icons for skills and contact information
- **Google Fonts**: Inter font family for typography

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## Deployment Options

### 1. GitHub Pages
1. Create a new repository on GitHub
2. Upload all files to the repository
3. Go to Settings > Pages
4. Select "Deploy from a branch" and choose "main"
5. Your portfolio will be available at `https://yourusername.github.io/repository-name`

### 2. Netlify
1. Create account at netlify.com
2. Drag and drop your project folder
3. Your site will be deployed automatically

### 3. Vercel
1. Create account at vercel.com
2. Import your GitHub repository
3. Deploy with one click

## Tips for Internship Applications

1. **Keep it Updated**: Regularly update your projects and skills
2. **Add Real Projects**: Replace example projects with actual work
3. **Professional Email**: Use a professional email address
4. **LinkedIn Integration**: Ensure your LinkedIn profile matches your portfolio
5. **Mobile Optimization**: Test on mobile devices as recruiters often view on phones
6. **Loading Speed**: Optimize images and keep the site fast
7. **Contact Information**: Make it easy for employers to reach you

## Customization Examples

### Adding a New Skill Category
```html
<div class="skill-category">
    <h3>Cloud Platforms</h3>
    <div class="skill-items">
        <div class="skill-item">
            <i class="fab fa-aws"></i>
            <span>AWS</span>
        </div>
        <div class="skill-item">
            <i class="fab fa-microsoft"></i>
            <span>Azure</span>
        </div>
    </div>
</div>
```

### Adding a New Project
```html
<div class="project-card">
    <div class="project-image">
        <i class="fas fa-mobile-alt"></i>
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description here...</p>
        <div class="project-tech">
            <span class="tech-tag">React Native</span>
            <span class="tech-tag">Firebase</span>
        </div>
        <div class="project-links">
            <a href="your-github-link" class="project-link">
                <i class="fab fa-github"></i> Code
            </a>
        </div>
    </div>
</div>
```

## Support

If you need help customizing this portfolio or have questions about web development, feel free to reach out!

## License

This portfolio template is free to use and modify for personal and educational purposes.

---

**Good luck with your internship applications!** 🚀