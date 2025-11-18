# Portfolio Website - Harshit Mishra

A modern, professional portfolio website showcasing skills, projects, and achievements. Built with HTML, CSS, and JavaScript, featuring advanced animations and interactive elements.

## 🚀 Features

### Design & UI
- **Modern Dark Theme** - Sleek dark color scheme with gradient accents
- **Fully Responsive** - Works perfectly on all devices (desktop, tablet, mobile)
- **Smooth Animations** - Engaging animations and transitions throughout
- **Interactive Elements** - Hover effects, parallax scrolling, and dynamic interactions

### Sections
1. **Hero Section** - Eye-catching introduction with typing animation
2. **About Me** - Personal information and statistics
3. **Skills & Technologies** - Animated skill bars and tech icons
4. **Featured Projects** - Project showcase with hover effects
5. **Education** - Timeline-based education history
6. **Contact** - Contact form and social links

### Advanced Features
- ✨ Smooth scroll navigation
- 🎯 Active section highlighting
- 📊 Animated progress bars
- 🔢 Counter animations
- 🎨 Parallax effects
- 📱 Mobile-friendly hamburger menu
- ⬆️ Back to top button
- ⌨️ Keyboard navigation support
- 🎭 Project card tilt effects
- 💫 Floating animations

## 📁 Project Structure

```
portfolio-website/
│
├── index.html          # Main HTML structure
├── styles.css          # All styling and animations
├── script.js           # JavaScript functionality
└── README.md          # Project documentation
```

## 🛠️ Setup Instructions

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A code editor (VS Code, Sublime Text, etc.) - optional for editing

### Installation

1. **Download/Clone the files**
   - Download all files to a folder on your computer
   - Or clone if using version control

2. **Open the website**
   - Simply open `index.html` in your web browser
   - Or use a local server for better performance:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```

3. **Access the website**
   - Open your browser and navigate to:
     - `file:///path/to/index.html` (direct file)
     - `http://localhost:8000` (if using a server)

## 🎨 Customization

### Personal Information
Edit the following in `index.html`:
- Name: Update `<h1 class="hero-name">` section
- About text: Modify the `<p>` tags in the About section
- Skills: Adjust skill percentages in the Skills section
- Projects: Update project cards with your own projects
- Education: Modify timeline items with your education details
- Contact: Update email, phone, and location in Contact section

### Colors & Styling
Modify CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #8b5cf6;    /* Secondary color */
    --accent-color: #ec4899;       /* Accent color */
    /* ... more variables */
}
```

### Social Links
Update social media links in:
- Hero section: `.social-links`
- Contact section: `.social-links-large`

Replace `#` with your actual profile URLs.

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

## 🎯 Performance

- Optimized animations using CSS transforms
- Throttled scroll events for better performance
- Lazy loading with Intersection Observer API
- Minimal dependencies (only Font Awesome for icons)

## 📝 Notes

- The contact form currently logs to console. To make it functional, integrate with a backend service or email service like:
  - Formspree
  - EmailJS
  - Your own backend API

- Update project links and GitHub repositories with your actual project URLs

- Replace placeholder images/content with your own portfolio content

## 🔧 Technologies Used

- **HTML5** - Structure
- **CSS3** - Styling and animations
- **JavaScript (ES6+)** - Interactivity
- **Font Awesome** - Icons
- **Google Fonts (Poppins)** - Typography

## 📄 License

This project is open source and available for personal and commercial use.

## 👤 Author

**Harshit Mishra**
- B.Tech Computer Science Student
- Portfolio: [Your Portfolio URL]
- Email: harshit.mishra@example.com

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- Inspiration from modern portfolio designs

---

**Built with ❤️ by Harshit Mishra**

For any questions or suggestions, feel free to reach out!
